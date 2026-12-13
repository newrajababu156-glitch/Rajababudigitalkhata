```html
<!DOCTYPE html>
<html lang="hi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>Raja Babu Digital Khata — Smart Khata</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&family=Noto+Sans+Devanagari:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <style>
    /* Theme & Surface Design Tokens */
    :root {
      --bg-deep: #041d16;
      --bg-emerald: #063b2b;
      --bg-card: #084734;
      --gold-primary: #d4af37;
      --gold-bright: #f5c542;
      --gold-dark: #9a7416;
    }

    * {
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
      font-family: 'Inter', 'Noto Sans Devanagari', sans-serif;
    }

    body {
      background-color: var(--bg-deep);
      color: #f8fafc;
      margin: 0;
      padding: 0;
      overflow-x: hidden;
      min-height: 100vh;
    }

    .curtain-bg {
      background-color: #05231a;
      background-image:
        radial-gradient(circle at 50% 20%, rgba(16, 185, 129, 0.24) 0%, rgba(4, 24, 18, 0.95) 72%),
        repeating-linear-gradient(
          90deg,
          rgba(0, 0, 0, 0.34) 0px,
          rgba(16, 185, 129, 0.07) 12px,
          rgba(0, 0, 0, 0.4) 24px
        );
    }

    .gold-pill {
      background: linear-gradient(135deg, #d4af37 0%, #f5c542 55%, #b8860b 100%);
      color: #161002;
      box-shadow: 0 4px 14px rgba(212, 175, 55, 0.35);
    }

    .silver-3d-btn {
      background: linear-gradient(180deg, #9ca3af 0%, #4b5563 52%, #374151 55%, #6b7280 100%);
      border: 2px solid #e5e7eb;
      box-shadow: 0 4px 10px rgba(0, 0, 0, 0.55);
      text-shadow: 0 1px 2px rgba(0, 0, 0, 0.85);
    }

    .emerald-card {
      background: linear-gradient(160deg, #094634 0%, #063b2b 100%);
      border: 1.5px solid rgba(212, 175, 55, 0.7);
      box-shadow: 0 6px 16px rgba(0, 0, 0, 0.42);
      transition: transform 0.14s ease, border-color 0.14s ease;
    }

    .emerald-card:active {
      transform: scale(0.97);
      border-color: #f5c542;
    }

    .ornate-login-box {
      background: linear-gradient(180deg, #0d332c 0%, #07221d 100%);
      border: 2.5px solid #d4af37;
      box-shadow: 0 18px 45px rgba(0, 0, 0, 0.82);
    }

    ::-webkit-scrollbar {
      width: 5px;
      height: 5px;
    }
    ::-webkit-scrollbar-track {
      background: #041d16;
    }
    ::-webkit-scrollbar-thumb {
      background: #d4af37;
      border-radius: 9999px;
    }

    @keyframes ringBell {
      0%, 100% { transform: rotate(0deg); }
      20% { transform: rotate(16deg); }
      40% { transform: rotate(-14deg); }
      60% { transform: rotate(10deg); }
      80% { transform: rotate(-8deg); }
    }
    .animate-ring {
      animation: ringBell 1.3s ease-in-out infinite;
    }

    /* Full-Scale Print Rules Without Clipping or Shrinking */
    @media print {
      @page {
        size: A4 portrait;
        margin: 10mm;
      }
      html, body {
        background: #ffffff !important;
        color: #000000 !important;
        width: 100% !important;
        height: auto !important;
        min-height: 0 !important;
        overflow: visible !important;
        display: block !important;
      }
      body > *:not(#print-area) {
        display: none !important;
      }
      .no-print {
        display: none !important;
      }
      #print-area {
        display: block !important;
        position: static !important;
        width: 100% !important;
        max-width: 100% !important;
        padding: 0 !important;
        margin: 0 !important;
        background: #ffffff !important;
        color: #000000 !important;
        overflow: visible !important;
      }
      #print-area table {
        width: 100% !important;
        table-layout: auto !important;
        border-collapse: collapse !important;
      }
      #print-area tr, #print-area .print-total-box {
        break-inside: avoid !important;
        page-break-inside: avoid !important;
      }
      #print-area * {
        color: #000000 !important;
        border-color: #222222 !important;
        box-shadow: none !important;
      }
    }
  </style>
</head>
<body class="min-h-screen flex flex-col items-center justify-start selection:bg-amber-400 selection:text-black">

  <!-- ==================== 1. SPLASH SCREEN WITH BELL + HINDI WELCOME SPEECH ==================== -->
  <div id="splash-screen" onclick="handleSplashTap()" class="fixed inset-0 z-50 curtain-bg flex flex-col items-center justify-between py-9 px-6 no-print cursor-pointer transition-opacity duration-300">
    <div class="w-full max-w-md flex items-center justify-between text-xs text-emerald-200/85">
      <span class="font-mono bg-black/45 px-2.5 py-1 rounded-full border border-amber-500/40">v1.2.4.0 • RAJA BABU DIGITAL KHATA</span>
      <div class="flex items-center gap-1.5">
        <span id="splash-live-seconds" class="font-mono bg-emerald-950/90 border border-amber-400/70 text-amber-300 px-2.5 py-1 rounded-full text-xs font-black">0.0s</span>
        <button type="button" onclick="event.stopPropagation(); soundEngine.playWelcomeGreeting(true); showToast('🔔 स्वागत है राजा बाबू डिजिटल खाता में')" class="flex items-center gap-1 bg-amber-500/20 border border-amber-400/70 text-amber-300 px-2.5 py-1 rounded-full text-xs font-bold">
          <span class="animate-ring inline-block">🔔</span> नमस्ते
        </button>
      </div>
    </div>

    <div class="flex flex-col items-center text-center my-auto">
      <div class="relative w-40 h-40 flex items-center justify-center mb-4">
        <div class="absolute inset-2 rotate-45 rounded-3xl bg-gradient-to-br from-emerald-600 via-emerald-800 to-emerald-950 border-4 border-[#d4af37] shadow-[0_0_35px_rgba(212,175,55,0.45)]"></div>
        <div class="relative z-10 flex flex-col items-center">
          <span class="text-3xl font-black tracking-tight text-transparent bg-clip-text bg-gradient-to-b from-amber-200 via-amber-400 to-red-400">
            567-RB
          </span>
          <div class="mt-1.5 flex gap-1 bg-white/95 px-2.5 py-1 rounded-lg border-2 border-[#d4af37] shadow">
            <span class="text-emerald-950 font-black text-xs px-1 border-r border-emerald-300">K</span>
            <span class="text-emerald-950 font-black text-xs px-1 border-r border-emerald-300">H</span>
            <span class="text-emerald-950 font-black text-xs px-1 border-r border-emerald-300">A</span>
            <span class="text-emerald-950 font-black text-xs px-1 border-r border-emerald-300">T</span>
            <span class="text-emerald-950 font-black text-xs px-1">A</span>
          </div>
        </div>
      </div>
      <h1 class="text-2xl sm:text-3xl font-black text-amber-300 tracking-wide">RAJA BABU DIGITAL KHATA</h1>
      <p class="text-emerald-200 text-xs sm:text-sm mt-1">स्वागत है राजा बाबू डिजिटल खाता में • स्मार्ट खाता • PF / Govt पूल</p>
      <div id="splash-speech-status" class="mt-3 inline-flex items-center gap-2 bg-black/50 border border-[#d4af37]/50 px-3 py-1 rounded-full text-[11px] font-bold text-amber-200">
        <span>🗣️</span>
        <span id="splash-speech-text">"स्वागत है राजा बाबू डिजिटल खाता में"</span>
      </div>
    </div>

    <div class="w-full max-w-md space-y-2.5">
      <div class="relative w-full h-6 bg-black/75 rounded-full border-2 border-[#d4af37]/70 p-0.5 overflow-hidden">
        <div id="splash-bar" class="h-full rounded-full bg-gradient-to-r from-emerald-500 via-lime-400 to-amber-400 transition-all duration-100" style="width: 10%;"></div>
        <span id="splash-percent" class="absolute inset-0 flex items-center justify-center text-[11px] font-extrabold text-white">0.0s</span>
      </div>
      <div class="flex items-center justify-between text-amber-300 font-bold text-[11px]">
        <span>बोलना व टाइमर पूरा होते ही Login स्क्रीन खुलेगी</span>
        <button type="button" onclick="event.stopPropagation(); forceAdvanceToLogin()" class="underline text-amber-200 hover:text-white">आगे बढ़ें →</button>
      </div>
    </div>
  </div>

  <!-- ==================== 2. AUTH SCREEN (LOGIN / NEW REGISTER / FORMAT RESET) ==================== -->
  <div id="auth-screen" class="hidden fixed inset-0 z-40 curtain-bg overflow-y-auto py-6 px-4 flex flex-col items-center justify-center no-print">
    <div class="w-full max-w-md flex items-center justify-between mb-3">
      <div class="inline-flex items-center gap-2 bg-emerald-950/95 border border-[#d4af37] px-3.5 py-1.5 rounded-full shadow-lg">
        <span class="text-amber-400 text-base">🔐</span>
        <span class="font-extrabold text-amber-300 text-xs sm:text-sm tracking-wide">ACCOUNT AUTHENTICATION</span>
      </div>
      <div class="flex gap-1.5">
        <button type="button" onclick="switchAuthMode('login')" class="px-2.5 py-1 rounded-full bg-emerald-900 border border-[#d4af37]/70 text-amber-200 font-extrabold text-[11px]">
          Login
        </button>
        <button type="button" onclick="switchAuthMode('register')" class="px-2.5 py-1 rounded-full gold-pill font-black text-[11px]">
          New Register
        </button>
        <button type="button" onclick="switchAuthMode('format')" class="px-2.5 py-1 rounded-full bg-red-950 border border-red-400/70 text-red-200 font-extrabold text-[11px]">
          Format Reset
        </button>
      </div>
    </div>

    <!-- Registration / Format Status Banner -->
    <div id="auth-success-banner" class="hidden w-full max-w-md mb-3 bg-emerald-900/95 border-2 border-lime-400 rounded-2xl p-3.5 text-xs text-white shadow-xl space-y-1">
      <div class="flex items-center justify-between">
        <span id="auth-banner-title" class="font-black text-lime-300 text-sm">✅ Registration Successfully!</span>
        <button type="button" onclick="document.getElementById('auth-success-banner').classList.add('hidden')" class="text-lime-200 font-bold text-xs">✕</button>
      </div>
      <p id="auth-success-details" class="text-emerald-100 leading-relaxed"></p>
    </div>

    <!-- 2A. STRICT USER ID & PASSWORD LOGIN CARD -->
    <div id="login-card" class="hidden w-full max-w-md relative mt-1">
      <div class="mx-auto w-56 bg-gradient-to-b from-amber-300 to-[#d4af37] text-emerald-950 font-black text-center py-1.5 rounded-t-2xl border-t-2 border-x-2 border-amber-200 text-sm">
        🔑 Registered User ID &amp; Password
      </div>
      <div class="ornate-login-box rounded-2xl p-5 space-y-3.5">
        <div class="bg-emerald-950/90 border border-[#d4af37]/50 rounded-xl p-2.5 text-[11px] text-amber-200 leading-relaxed">
          रजिस्टर्ड <b>User ID / Mobile</b> और <b>सही Password</b> के बिना प्रवेश नहीं होगा। नया खाता बनाने के लिए <b>New Register</b> चुनें।
        </div>

        <div>
          <label class="block text-xs font-bold text-amber-200 mb-1">Registered User ID या Mobile Number *</label>
          <input id="login-userid" type="text" value="" autocomplete="off" placeholder="Enter registered User ID or 10-digit Mobile" class="w-full bg-[#041814] border border-emerald-600/70 rounded-xl px-3 py-2.5 text-sm text-white focus:outline-none focus:border-amber-400" />
        </div>

        <div>
          <label class="block text-xs font-bold text-amber-200 mb-1">Password *</label>
          <input id="login-password" type="password" value="" autocomplete="new-password" placeholder="Enter your exact password" class="w-full bg-[#041814] border border-emerald-600/70 rounded-xl px-3 py-2.5 text-sm text-white focus:outline-none focus:border-amber-400" />
        </div>

        <div class="flex flex-wrap items-center justify-between gap-2 pt-1">
          <button type="button" onclick="handleLogin()" class="silver-3d-btn px-7 py-2.5 rounded-full text-white font-extrabold text-sm active:scale-95 transition">
            Login
          </button>
          <div class="flex flex-col items-end gap-1">
            <button type="button" onclick="switchAuthMode('format')" class="text-xs text-rose-300 underline font-extrabold">
              पासवर्ड भूल गए? Format करके रीसेट करें
            </button>
            <button type="button" onclick="switchAuthMode('register')" class="text-[11px] text-amber-300 underline font-bold">
              नया User ID / Password रजिस्टर करें
            </button>
          </div>
        </div>
      </div>
    </div>

    <!-- 2B. NEW REGISTRATION CARD -->
    <div id="register-card" class="w-full max-w-md relative mt-1">
      <div class="mx-auto w-64 bg-gradient-to-r from-emerald-800 via-emerald-700 to-emerald-800 border-2 border-[#d4af37] rounded-2xl py-2 px-4 text-center shadow-xl -mb-3 relative z-10">
        <div class="text-[10px] font-bold text-amber-200 uppercase">🎁 New Registration</div>
        <div class="text-base font-black text-white">Name + Mobile + OTP + Password</div>
      </div>

      <div class="bg-[#07372b] border-2 border-[#d4af37] rounded-3xl p-5 pt-7 shadow-2xl space-y-3">
        <div>
          <label class="block text-xs font-bold text-amber-200 mb-1">पूरा नाम (Full Name) *</label>
          <input id="reg-name" type="text" value="" placeholder="Enter your full name" class="w-full bg-[#041d16] border border-emerald-600/60 rounded-xl px-3 py-2 text-sm text-white focus:outline-none" />
        </div>

        <div>
          <label class="block text-xs font-bold text-amber-200 mb-1">Mobile Number (10 अंक) *</label>
          <div class="flex items-center bg-[#041d16] border border-emerald-600/60 rounded-xl px-3 py-2">
            <span class="text-amber-300 font-bold text-sm pr-2 border-r border-emerald-800">+91</span>
            <input id="reg-mobile" type="tel" value="" placeholder="Enter 10-digit mobile number" class="bg-transparent w-full pl-2.5 text-sm text-white focus:outline-none" />
          </div>
        </div>

        <div>
          <label class="block text-xs font-bold text-amber-200 mb-1">OTP सत्यापन *</label>
          <div class="flex gap-2">
            <input id="reg-otp" type="text" maxlength="6" value="" placeholder="Enter OTP" class="flex-1 bg-[#041d16] border border-emerald-600/60 rounded-xl px-3 py-2 text-sm text-white focus:outline-none" />
            <button type="button" onclick="generateRegOTP()" class="silver-3d-btn px-3.5 py-2 rounded-xl text-xs font-extrabold text-white shrink-0">
              Send OTP
            </button>
          </div>
          <p id="reg-otp-hint" class="text-[11px] text-emerald-300 mt-1">रजिस्टर करने के लिए Send OTP दबाएं।</p>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
          <div>
            <label class="block text-xs font-bold text-amber-200 mb-1">अपना Password बनाएं * (4+ अक्षर)</label>
            <input id="reg-password" type="password" value="" autocomplete="new-password" placeholder="Create password" class="w-full bg-[#041d16] border border-emerald-600/60 rounded-xl px-3 py-2 text-sm text-white focus:outline-none" />
          </div>
          <div>
            <label class="block text-xs font-bold text-amber-200 mb-1">Confirm Password *</label>
            <input id="reg-confirm-password" type="password" value="" autocomplete="new-password" placeholder="Confirm password" class="w-full bg-[#041d16] border border-emerald-600/60 rounded-xl px-3 py-2 text-sm text-white focus:outline-none" />
          </div>
        </div>

        <button type="button" onclick="handleRegister()" class="w-full gold-pill py-2.5 rounded-full font-black text-sm tracking-wide mt-1">
          Verify OTP &amp; Complete Registration
        </button>

        <div class="text-center pt-1">
          <button type="button" onclick="switchAuthMode('login')" class="text-xs text-amber-300 underline font-semibold">
            पहले से User ID / Password बना है? Login करें
          </button>
        </div>
      </div>
    </div>

    <!-- 2C. FORMAT + MOBILE + NAME + OTP PASSWORD RECOVERY CARD -->
    <div id="format-card" class="hidden w-full max-w-md relative mt-1">
      <div class="mx-auto w-64 bg-gradient-to-r from-red-900 via-red-700 to-red-900 border-2 border-[#d4af37] rounded-2xl py-2 px-4 text-center shadow-xl -mb-3 relative z-10">
        <div class="text-[10px] font-bold text-amber-200 uppercase">⚠️ Password Recovery</div>
        <div class="text-base font-black text-white">Format + Mobile + Name + OTP</div>
      </div>

      <div class="bg-[#07372b] border-2 border-red-400/80 rounded-3xl p-5 pt-7 shadow-2xl space-y-3">
        <div class="bg-red-950/75 border border-red-400/60 rounded-xl p-2.5 text-[11px] text-red-100 leading-relaxed">
          <b>बिना Format के Password बदला नहीं जाएगा!</b> पहले <b>Format करें</b> दबाएं, फिर रजिस्टर्ड <b>Mobile Number + पूरा नाम + OTP सत्यापन</b> के बाद ही नया Password सेट करें।
        </div>

        <div class="flex items-center justify-between bg-[#041d16] border border-[#d4af37]/50 rounded-xl px-3 py-2">
          <span id="format-status-badge" class="text-xs font-extrabold text-amber-300">चरण 1: Format Lock आवश्यक</span>
          <button type="button" onclick="executeFormatPasswordLock()" class="px-3 py-1 rounded-lg bg-red-600 hover:bg-red-500 text-white font-black text-xs">
            🧨 Format करें
          </button>
        </div>

        <div>
          <label class="block text-xs font-bold text-amber-200 mb-1">रजिस्टर्ड Mobile Number (10 अंक) *</label>
          <input id="fmt-mobile" type="tel" value="" placeholder="Enter registered 10-digit mobile" class="w-full bg-[#041d16] border border-emerald-600/60 rounded-xl px-3 py-2 text-sm text-white focus:outline-none" />
        </div>

        <div>
          <label class="block text-xs font-bold text-amber-200 mb-1">रजिस्टर्ड पूरा नाम (Full Name) *</label>
          <input id="fmt-name" type="text" value="" placeholder="Enter registered full name" class="w-full bg-[#041d16] border border-emerald-600/60 rounded-xl px-3 py-2 text-sm text-white focus:outline-none" />
        </div>

        <div>
          <label class="block text-xs font-bold text-amber-200 mb-1">OTP सत्यापन *</label>
          <div class="flex gap-2">
            <input id="fmt-otp" type="text" maxlength="6" value="" placeholder="Enter OTP" class="flex-1 bg-[#041d16] border border-emerald-600/60 rounded-xl px-3 py-2 text-sm text-white focus:outline-none" />
            <button type="button" onclick="generateFormatOTP()" class="silver-3d-btn px-3.5 py-2 rounded-xl text-xs font-extrabold text-white shrink-0">
              Send OTP
            </button>
          </div>
          <p id="fmt-otp-hint" class="text-[11px] text-emerald-300 mt-1">पहले Format करें, फिर Mobile + Name डालकर OTP भेजें।</p>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
          <div>
            <label class="block text-xs font-bold text-amber-200 mb-1">नया Password बनाएं * (4+ अक्षर)</label>
            <input id="fmt-new-password" type="password" value="" autocomplete="new-password" placeholder="New password" class="w-full bg-[#041d16] border border-emerald-600/60 rounded-xl px-3 py-2 text-sm text-white focus:outline-none" />
          </div>
          <div>
            <label class="block text-xs font-bold text-amber-200 mb-1">नया Confirm Password *</label>
            <input id="fmt-confirm-password" type="password" value="" autocomplete="new-password" placeholder="Confirm new password" class="w-full bg-[#041d16] border border-emerald-600/60 rounded-xl px-3 py-2 text-sm text-white focus:outline-none" />
          </div>
        </div>

        <button type="button" onclick="handleFormatPasswordReset()" class="w-full gold-pill py-2.5 rounded-full font-black text-sm tracking-wide mt-1">
          Verify OTP &amp; Save New Password
        </button>

        <div class="text-center pt-1">
          <button type="button" onclick="switchAuthMode('login')" class="text-xs text-amber-300 underline font-semibold">
            ← Login स्क्रीन पर वापस जाएं
          </button>
        </div>
      </div>
    </div>
  </div>

  <!-- ==================== 3. MAIN APPLICATION SHELL ==================== -->
  <div id="main-app" class="hidden w-full max-w-5xl min-h-screen flex flex-col pb-24 no-print">

    <!-- TOP HEADER BAR + SEARCH + MACRO CHIPS -->
    <header class="sticky top-0 z-30 bg-[#05241b]/95 backdrop-blur-md border-b border-[#d4af37]/50 px-3 py-2.5 shadow-lg">
      <div class="flex items-center justify-between gap-2">
        <div class="flex items-center gap-1.5">
          <button type="button" onclick="openProfileModal()" class="relative w-11 h-11 rounded-xl bg-[#063b2b] border-2 border-[#d4af37] flex items-center justify-center overflow-hidden shadow active:scale-95 transition" title="प्रोफ़ाइल कार्ड">
            <img id="header-avatar-img" src="" alt="Profile" class="hidden w-full h-full object-cover" />
            <span id="header-avatar-icon" class="text-xl">🧔‍♂️</span>
            <span class="absolute -top-1 -right-1 w-4 h-4 rounded-full bg-red-600 text-[9px] font-black text-white flex items-center justify-center border border-white">1</span>
          </button>
          <div class="hidden sm:flex flex-col">
            <span id="header-user-name" class="text-xs font-extrabold text-amber-300 leading-tight">Raja Babu</span>
            <div class="flex items-center gap-1 mt-0.5">
              <button type="button" onclick="openAuthScreen('login')" class="text-[10px] bg-emerald-900 border border-[#d4af37]/60 text-amber-200 px-1.5 py-0.5 rounded font-bold hover:bg-emerald-800">Login</button>
              <button type="button" onclick="openAuthScreen('register')" class="text-[10px] bg-amber-500/20 border border-[#d4af37]/60 text-amber-300 px-1.5 py-0.5 rounded font-bold hover:bg-amber-500/30">Register</button>
            </div>
          </div>
        </div>

        <div class="flex items-center gap-2 bg-[#063b2b] border-2 border-[#d4af37] rounded-full pl-2 pr-1.5 py-1 shadow">
          <div class="w-8 h-8 rounded-full gold-pill flex items-center justify-center font-black text-base">
            ₹
          </div>
          <div class="flex flex-col pr-1">
            <div class="flex items-center gap-1">
              <span class="text-[10px] text-emerald-200 font-bold leading-none">शेष बैलेंस</span>
              <span id="header-active-deduct-badge" class="text-[9px] font-black px-1.5 py-0.2 rounded bg-amber-400/20 border border-amber-400/70 text-amber-300 leading-tight">PF खाता</span>
            </div>
            <span id="header-baki-amount" class="text-sm sm:text-base font-black text-white tracking-tight leading-tight">₹1,731</span>
          </div>
          <button type="button" onclick="openIncomeModal()" class="w-8 h-8 rounded-full bg-emerald-500 hover:bg-emerald-400 text-emerald-950 font-black text-lg flex items-center justify-center shadow active:scale-90 transition" title="PF / Government खाता में पैसा जोड़ें">
            +
          </button>
        </div>

        <div class="flex items-center gap-1.5">
          <button type="button" onclick="toggleSound()" id="sound-toggle-btn" class="w-9 h-9 rounded-full bg-[#063b2b] border border-[#d4af37]/60 text-amber-300 flex items-center justify-center text-sm shadow active:scale-90" title="आवाज़ चालू/बंद">
            🔊
          </button>
          <button type="button" onclick="openPrintReport('all')" class="w-9 h-9 rounded-full bg-[#063b2b] border border-[#d4af37]/60 text-emerald-300 flex items-center justify-center text-sm shadow active:scale-90" title="A4 प्रिंट व डाउनलोड">
            🖨️
          </button>
        </div>
      </div>

      <!-- Search Bar with Camera & Macro -->
      <div class="mt-2.5 flex items-center gap-1.5 bg-[#063b2b] border-2 border-[#d4af37]/80 rounded-full pl-3.5 pr-1.5 py-1 shadow-inner">
        <span class="text-emerald-300 text-sm">🔍</span>
        <input id="global-search-input" type="text" oninput="handleGlobalSearch(this.value)" placeholder="खर्च, राशन आइटम, बीमा या लोन का नाम खोजें..." class="bg-transparent flex-1 text-xs sm:text-sm text-white placeholder-emerald-200/60 focus:outline-none min-w-0" />
        <button type="button" onclick="openCameraModal('search')" class="w-8 h-8 rounded-full bg-emerald-900/90 hover:bg-emerald-800 border border-[#d4af37]/50 text-amber-300 flex items-center justify-center text-xs shrink-0" title="कैमरा">
          📷
        </button>
        <button type="button" onclick="triggerVoiceOrMacro()" class="w-8 h-8 rounded-full bg-emerald-900/90 hover:bg-emerald-800 border border-[#d4af37]/50 text-emerald-200 flex items-center justify-center text-xs shrink-0" title="वॉयस / मैक्रो">
          🎙️
        </button>
        <button type="button" onclick="executeSearchJump()" class="bg-gradient-to-b from-emerald-500 to-emerald-700 hover:from-emerald-400 hover:to-emerald-600 text-white font-extrabold text-xs px-3.5 py-1.5 rounded-full border border-emerald-300/40 shadow active:scale-95 shrink-0">
          Search
        </button>
      </div>

      <!-- Macro Quick Filter Chips -->
      <div class="mt-1.5 flex items-center gap-1.5 overflow-x-auto pb-0.5 text-[10px]">
        <span class="text-amber-300 font-extrabold shrink-0">⚡ Macro:</span>
        <button type="button" onclick="applyMacro('चावल')" class="px-2 py-0.5 rounded-full bg-emerald-950 border border-[#d4af37]/40 text-emerald-200 font-bold shrink-0">🌾 चावल</button>
        <button type="button" onclick="applyMacro('तेल')" class="px-2 py-0.5 rounded-full bg-emerald-950 border border-[#d4af37]/40 text-emerald-200 font-bold shrink-0">🛢️ तेल</button>
        <button type="button" onclick="applyMacro('Loan')" class="px-2 py-0.5 rounded-full bg-emerald-950 border border-[#d4af37]/40 text-emerald-200 font-bold shrink-0">🤝 लोन</button>
        <button type="button" onclick="applyMacro('Shopping')" class="px-2 py-0.5 rounded-full bg-emerald-950 border border-[#d4af37]/40 text-emerald-200 font-bold shrink-0">🛍️ शॉपिंग</button>
        <button type="button" onclick="clearSearch()" class="px-2 py-0.5 rounded-full bg-red-950/80 border border-red-400/40 text-red-200 font-bold shrink-0">✕ साफ़</button>
      </div>
    </header>

    <!-- LIVE SEARCH RESULTS DRAWER -->
    <div id="search-results-section" class="hidden mx-3 mt-3 bg-[#063b2b] border-2 border-[#d4af37] rounded-2xl p-3 shadow-2xl space-y-2">
      <div class="flex items-center justify-between">
        <span class="text-xs font-extrabold text-amber-300">🔎 खोज परिणाम (<span id="search-count">0</span>)</span>
        <button type="button" onclick="clearSearch()" class="text-xs text-red-300 font-bold">बंद करें ✕</button>
      </div>
      <div id="search-results-container" class="max-h-60 overflow-y-auto space-y-1.5"></div>
    </div>

    <!-- ==================== TAB 1: HOME HUB ==================== -->
    <main id="tab-home" class="px-3 pt-4 space-y-5">
      <div class="flex items-center justify-center gap-2 text-amber-300 font-extrabold text-xs sm:text-sm tracking-wider">
        <span>▼</span>
        <span>मुख्य खाता सेक्शन (MAIN ACCOUNT HUB)</span>
        <span>▼</span>
      </div>

      <div class="grid grid-cols-3 gap-2.5 sm:gap-4">
        <button type="button" onclick="switchTab('expenses')" class="emerald-card rounded-2xl p-2.5 sm:p-4 flex flex-col items-center text-center">
          <div id="hub-expense-total" class="w-full bg-black/45 border border-[#d4af37]/45 rounded-lg py-1 px-1.5 text-amber-300 font-black text-xs sm:text-sm mb-2.5">
            ₹9,921
          </div>
          <div class="w-12 h-12 sm:w-14 sm:h-14 rounded-2xl bg-amber-500/15 border border-[#d4af37]/50 flex items-center justify-center text-2xl sm:text-3xl mb-2">
            🧾
          </div>
          <div class="font-extrabold text-white text-xs sm:text-sm leading-tight">दैनिक खर्च</div>
          <div id="hub-expense-count" class="text-[10px] sm:text-xs text-emerald-300 mt-0.5">8 एंट्री</div>
        </button>

        <button type="button" onclick="switchTab('ration')" class="emerald-card rounded-2xl p-2.5 sm:p-4 flex flex-col items-center text-center">
          <div id="hub-ration-total" class="w-full bg-black/45 border border-[#d4af37]/45 rounded-lg py-1 px-1.5 text-amber-300 font-black text-xs sm:text-sm mb-2.5">
            530 आइटम
          </div>
          <div class="w-12 h-12 sm:w-14 sm:h-14 rounded-2xl bg-amber-500/15 border border-[#d4af37]/50 flex items-center justify-center text-2xl sm:text-3xl mb-2">
            🏪
          </div>
          <div class="font-extrabold text-white text-xs sm:text-sm leading-tight">राशन व रेट</div>
          <div class="text-[10px] sm:text-xs text-emerald-300 mt-0.5">फोटो कैटलॉग</div>
        </button>

        <button type="button" onclick="switchTab('loans')" class="emerald-card rounded-2xl p-2.5 sm:p-4 flex flex-col items-center text-center">
          <div id="hub-loan-total" class="w-full bg-black/45 border border-[#d4af37]/45 rounded-lg py-1 px-1.5 text-amber-300 font-black text-xs sm:text-sm mb-2.5">
            ₹50,500
          </div>
          <div class="w-12 h-12 sm:w-14 sm:h-14 rounded-2xl bg-amber-500/15 border border-[#d4af37]/50 flex items-center justify-center text-2xl sm:text-3xl mb-2">
            🤝
          </div>
          <div class="font-extrabold text-white text-xs sm:text-sm leading-tight">उधार / लोन</div>
          <div id="hub-loan-count" class="text-[10px] sm:text-xs text-emerald-300 mt-0.5">4 खाते</div>
        </button>

        <button type="button" onclick="switchTab('insurance')" class="emerald-card rounded-2xl p-2.5 sm:p-4 flex flex-col items-center text-center">
          <div id="hub-insurance-total" class="w-full bg-black/45 border border-[#d4af37]/45 rounded-lg py-1 px-1.5 text-lime-300 font-black text-xs sm:text-sm mb-2.5">
            ₹0
          </div>
          <div class="w-12 h-12 sm:w-14 sm:h-14 rounded-2xl bg-amber-500/15 border border-[#d4af37]/50 flex items-center justify-center text-2xl sm:text-3xl mb-2">
            🛡️
          </div>
          <div class="font-extrabold text-white text-xs sm:text-sm leading-tight">बीमा पॉलिसी</div>
          <div id="hub-insurance-count" class="text-[10px] sm:text-xs text-emerald-300 mt-0.5">0 पॉलिसी</div>
        </button>

        <button type="button" onclick="switchTab('income')" class="emerald-card rounded-2xl p-2.5 sm:p-4 flex flex-col items-center text-center">
          <div id="hub-income-total" class="w-full bg-black/45 border border-[#d4af37]/45 rounded-lg py-1 px-1.5 text-amber-300 font-black text-xs sm:text-sm mb-2.5">
            ₹11,652
          </div>
          <div class="w-12 h-12 sm:w-14 sm:h-14 rounded-2xl bg-amber-500/15 border border-[#d4af37]/50 flex items-center justify-center text-2xl sm:text-3xl mb-2">
            🏛️
          </div>
          <div class="font-extrabold text-white text-xs sm:text-sm leading-tight">PF / Govt आय</div>
          <div class="text-[10px] sm:text-xs text-emerald-300 mt-0.5">Pool Accounts</div>
        </button>

        <button type="button" onclick="switchTab('backup')" class="emerald-card rounded-2xl p-2.5 sm:p-4 flex flex-col items-center text-center">
          <div class="w-full bg-black/45 border border-[#d4af37]/45 rounded-lg py-1 px-1.5 text-amber-300 font-black text-xs sm:text-sm mb-2.5">
            JSON SAFE
          </div>
          <div class="w-12 h-12 sm:w-14 sm:h-14 rounded-2xl bg-amber-500/15 border border-[#d4af37]/50 flex items-center justify-center text-2xl sm:text-3xl mb-2">
            🗄️
          </div>
          <div class="font-extrabold text-white text-xs sm:text-sm leading-tight">बैकअप / रिस्टोर</div>
          <div class="text-[10px] sm:text-xs text-emerald-300 mt-0.5">530 JSON लोड</div>
        </button>
      </div>

      <div class="grid grid-cols-2 sm:grid-cols-4 gap-2">
        <button type="button" onclick="openExpenseModal()" class="py-2.5 px-3 rounded-xl gold-pill font-black text-xs active:scale-95">
          + नया खर्च लिखें
        </button>
        <button type="button" onclick="openIncomeModal()" class="py-2.5 px-3 rounded-xl bg-[#063b2b] border border-[#d4af37]/60 text-amber-200 font-extrabold text-xs active:scale-95">
          + PF / Govt जोड़ें
        </button>
        <button type="button" onclick="openLoanModal()" class="py-2.5 px-3 rounded-xl bg-[#063b2b] border border-[#d4af37]/60 text-amber-200 font-extrabold text-xs active:scale-95">
          + नया लोन दें
        </button>
        <button type="button" onclick="switchTab('insurance')" class="py-2.5 px-3 rounded-xl bg-[#063b2b] border border-[#d4af37]/60 text-lime-300 font-extrabold text-xs active:scale-95">
          🛡️ नई बीमा पॉलिसी
        </button>
      </div>

      <div class="bg-[#063b2b] border border-[#d4af37]/55 rounded-2xl p-3.5 shadow-lg space-y-3">
        <div class="flex items-center justify-between border-b border-emerald-800 pb-2">
          <div class="flex items-center gap-1.5">
            <span class="text-amber-400">🕒</span>
            <h2 class="text-xs sm:text-sm font-extrabold text-amber-300">हाल के खर्च (चयनित स्थायी खाते से कटे हुए)</h2>
          </div>
          <button type="button" onclick="switchTab('expenses')" class="text-xs text-emerald-300 font-bold underline">सभी देखें</button>
        </div>
        <div id="home-recent-expenses" class="space-y-2.5"></div>
      </div>
    </main>

    <!-- ==================== TAB 2: SEPARATE PF & GOVERNMENT ACCOUNTS ==================== -->
    <section id="tab-income" class="hidden px-3 pt-4 space-y-4">
      <div class="bg-[#063b2b] border-2 border-[#d4af37] rounded-2xl p-3.5 shadow-lg space-y-2.5">
        <div class="flex flex-wrap items-center justify-between gap-2">
          <div>
            <span class="text-xs font-black text-amber-300 uppercase tracking-wide">📌 Permanent Deduction Account (स्थायी कटौती खाता)</span>
            <p class="text-[11px] text-emerald-200">जिस खाते को आप चुनेंगे, वही स्थायी रूप से सेव रहेगा और खर्च / राशन बिल / EMI / लोन वहीं से कटेगा।</p>
          </div>
          <span id="permanent-account-indicator" class="px-3 py-1 rounded-full bg-amber-400 text-emerald-950 font-black text-xs">स्थायी चयन: PF खाता</span>
        </div>
        <div class="grid grid-cols-2 gap-2">
          <button type="button" id="select-deduct-PF" onclick="setPermanentDeductionAccount('PF')" class="py-2.5 px-3 rounded-xl font-black text-xs sm:text-sm border-2 transition flex items-center justify-between">
            <span>🏛️ PF खाता (PF Account)</span>
            <span id="pf-selector-balance" class="font-mono">₹1,731</span>
          </button>
          <button type="button" id="select-deduct-GOVERNMENT" onclick="setPermanentDeductionAccount('GOVERNMENT')" class="py-2.5 px-3 rounded-xl font-black text-xs sm:text-sm border-2 transition flex items-center justify-between">
            <span>🇮🇳 Government खाता (Govt)</span>
            <span id="gov-selector-balance" class="font-mono">₹0</span>
          </button>
        </div>
      </div>

      <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
        <div class="bg-[#063b2b] border-2 border-[#d4af37] rounded-2xl p-4 shadow-lg space-y-2">
          <div class="flex items-center justify-between">
            <span class="text-xs font-black text-amber-300">🏛️ PF ACCOUNT (PF खाता)</span>
            <button type="button" onclick="openIncomeModal('PF')" class="gold-pill px-3 py-1 rounded-xl font-black text-xs">+ PF जोड़ें</button>
          </div>
          <div id="pf-account-pool-big" class="text-2xl font-black text-white">₹11,652</div>
          <div id="pf-account-remaining-sub" class="text-xs text-lime-300 font-bold">शेष PF बैलेंस: ₹1,731</div>
        </div>

        <div class="bg-[#063b2b] border-2 border-[#d4af37] rounded-2xl p-4 shadow-lg space-y-2">
          <div class="flex items-center justify-between">
            <span class="text-xs font-black text-amber-300">🇮🇳 GOVERNMENT ACCOUNT (सरकारी खाता)</span>
            <button type="button" onclick="openIncomeModal('GOVERNMENT')" class="gold-pill px-3 py-1 rounded-xl font-black text-xs">+ Govt जोड़ें</button>
          </div>
          <div id="gov-account-pool-big" class="text-2xl font-black text-white">₹0</div>
          <div id="gov-account-remaining-sub" class="text-xs text-lime-300 font-bold">शेष Govt बैलेंस: ₹0</div>
        </div>
      </div>

      <div class="flex flex-wrap items-center justify-between gap-2 bg-[#04241a] border border-[#d4af37]/50 rounded-2xl px-3.5 py-2.5">
        <span id="income-pool-big" class="text-xs sm:text-sm font-black text-amber-300">कुल पूल: ₹11,652</span>
        <span id="income-remaining-sub" class="text-xs text-emerald-200 font-bold">कुल शेष: ₹1,731</span>
        <div class="flex gap-2">
          <button type="button" onclick="openPrintReport('income')" class="px-3 py-1.5 rounded-xl bg-emerald-950 border border-[#d4af37]/60 text-amber-200 font-bold text-xs">
            🖨️ प्रिंट
          </button>
          <button type="button" onclick="downloadReportFile('income')" class="px-3 py-1.5 rounded-xl bg-emerald-950 border border-[#d4af37]/60 text-lime-300 font-bold text-xs">
            📥 डाउनलोड
          </button>
        </div>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
        <div class="bg-[#052c21] border border-[#d4af37]/50 rounded-2xl p-3 space-y-2.5">
          <div class="flex items-center justify-between border-b border-emerald-800 pb-2">
            <h3 class="text-xs sm:text-sm font-black text-amber-300">🏛️ PF खाता एंट्री सूची</h3>
            <button type="button" onclick="openIncomeModal('PF')" class="text-[11px] text-lime-300 underline font-bold">+ नई PF एंट्री</button>
          </div>
          <div id="pf-income-list-container" class="space-y-2.5"></div>
        </div>

        <div class="bg-[#052c21] border border-[#d4af37]/50 rounded-2xl p-3 space-y-2.5">
          <div class="flex items-center justify-between border-b border-emerald-800 pb-2">
            <h3 class="text-xs sm:text-sm font-black text-amber-300">🇮🇳 Government खाता एंट्री सूची</h3>
            <button type="button" onclick="openIncomeModal('GOVERNMENT')" class="text-[11px] text-lime-300 underline font-bold">+ नई Govt एंट्री</button>
          </div>
          <div id="gov-income-list-container" class="space-y-2.5"></div>
        </div>
      </div>
    </section>

    <!-- ==================== TAB 3: EXPENSES BOOK ==================== -->
    <section id="tab-expenses" class="hidden px-3 pt-4 space-y-4">
      <div class="flex flex-wrap items-center justify-between gap-2 bg-[#063b2b] border-2 border-[#d4af37] rounded-2xl p-4 shadow-lg">
        <div>
          <span class="text-xs text-emerald-200 font-bold">कुल दैनिक खर्च (स्थायी खाते से कटा)</span>
          <div id="expense-tab-total" class="text-2xl font-black text-amber-300">₹9,921</div>
        </div>
        <div class="flex flex-wrap gap-2">
          <button type="button" onclick="openPrintReport('expenses')" class="px-3 py-2 rounded-xl bg-emerald-950 border border-[#d4af37]/60 text-amber-200 font-bold text-xs">
            🖨️ खर्च प्रिंट
          </button>
          <button type="button" onclick="downloadReportFile('expenses')" class="px-3 py-2 rounded-xl bg-emerald-950 border border-[#d4af37]/60 text-lime-300 font-bold text-xs">
            📥 डाउनलोड
          </button>
          <button type="button" onclick="openExpenseModal()" class="gold-pill px-4 py-2 rounded-xl font-black text-xs sm:text-sm">
            + नया खर्च
          </button>
        </div>
      </div>

      <div id="expenses-list-container" class="space-y-3"></div>
    </section>

    <!-- ==================== TAB 4: LOANS ==================== -->
    <section id="tab-loans" class="hidden px-3 pt-4 space-y-4">
      <div class="flex flex-wrap items-center justify-between gap-2 bg-[#063b2b] border-2 border-[#d4af37] rounded-2xl p-4 shadow-lg">
        <div>
          <span class="text-xs text-emerald-200 font-bold">कुल उधार / लोन मूलधन</span>
          <div id="loans-tab-total" class="text-2xl font-black text-amber-300">₹50,500</div>
        </div>
        <div class="flex flex-wrap gap-2">
          <button type="button" onclick="openPrintReport('loans')" class="px-3 py-2 rounded-xl bg-emerald-950 border border-[#d4af37]/60 text-amber-200 font-bold text-xs">
            🖨️ लोन प्रिंट
          </button>
          <button type="button" onclick="downloadReportFile('loans')" class="px-3 py-2 rounded-xl bg-emerald-950 border border-[#d4af37]/60 text-lime-300 font-bold text-xs">
            📥 डाउनलोड
          </button>
          <button type="button" onclick="openLoanModal()" class="gold-pill px-4 py-2 rounded-xl font-black text-xs sm:text-sm">
            + नया लोन प्रोफ़ाइल
          </button>
        </div>
      </div>

      <div id="loans-list-container" class="space-y-3"></div>
    </section>

    <!-- ==================== TAB 4B: INSURANCE POLICY (बीमा पॉलिसी) ==================== -->
    <section id="tab-insurance" class="hidden px-3 pt-4 space-y-4">
      <div class="flex flex-wrap items-center justify-between gap-2 bg-[#063b2b] border-2 border-[#d4af37] rounded-2xl p-4 shadow-lg">
        <div>
          <span class="text-xs text-emerald-200 font-bold">देश की कोई भी बीमा पॉलिसी • सरकारी फ़ॉर्म रजिस्ट्रेशन व EMI</span>
          <div id="insurance-tab-total" class="text-2xl font-black text-amber-300">₹0</div>
        </div>
        <div class="flex flex-wrap gap-2">
          <button type="button" onclick="openPrintReport('insurance')" class="px-3 py-2 rounded-xl bg-emerald-950 border border-[#d4af37]/60 text-amber-200 font-bold text-xs">
            🖨️ सभी बीमा प्रिंट
          </button>
          <button type="button" onclick="downloadReportFile('insurance')" class="px-3 py-2 rounded-xl bg-emerald-950 border border-[#d4af37]/60 text-lime-300 font-bold text-xs">
            📥 डाउनलोड
          </button>
          <button type="button" onclick="openInsuranceModal()" class="gold-pill px-4 py-2 rounded-xl font-black text-xs sm:text-sm">
            + नई बीमा पॉलिसी जोड़ें
          </button>
        </div>
      </div>

      <div class="bg-[#063b2b] border-2 border-[#d4af37] rounded-3xl p-4 sm:p-5 shadow-2xl space-y-3.5">
        <div class="flex flex-wrap items-center justify-between gap-2 border-b border-emerald-800 pb-2.5">
          <div>
            <span class="text-[10px] font-black uppercase tracking-wider bg-amber-400/20 text-amber-300 px-2.5 py-0.5 rounded-full border border-amber-400/50">🇮🇳 GOVERNMENT-STYLE FORM • ALL INDIA INSURANCE</span>
            <h3 class="text-sm sm:text-base font-black text-white mt-1">बीमा पॉलिसी पंजीकरण प्रपत्र (Insurance Policy Registration Form)</h3>
          </div>
          <span id="ins-deduct-account-pill" class="text-[11px] font-black px-3 py-1 rounded-full bg-emerald-950 border border-[#d4af37] text-amber-300">EMI कटौती खाता: PF खाता</span>
        </div>

        <div class="bg-emerald-950/90 border border-lime-400/50 rounded-xl p-2.5 text-[11px] text-lime-200 font-bold leading-relaxed">
          ℹ️ नियम: पॉलिसी <b>Submit</b> करते समय खाते से <b>कोई राशि नहीं कटेगी</b>। जब आप किसी पॉलिसी पर <b>💳 EMI / किस्त भरें</b> दबाएंगे, तब किस्त <b>दैनिक खर्च</b> में जुड़ेगी और चयनित स्थायी खाते से कटेगी।
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
          <div>
            <label class="block text-xs font-bold text-amber-200 mb-1">1. बीमा कंपनी का नाम (Insurance Company Name) *</label>
            <input id="ins-company-name" type="text" placeholder="जैसे: LIC, Star Health, ICICI Lombard, New India..." class="w-full bg-[#041d16] border border-emerald-600/70 rounded-xl px-3 py-2 text-xs sm:text-sm text-white focus:outline-none focus:border-amber-400" />
          </div>
          <div>
            <label class="block text-xs font-bold text-amber-200 mb-1">2. बीमा कंपनी का पता (Insurance Company Address) *</label>
            <input id="ins-company-address" type="text" placeholder="कंपनी / शाखा का पूरा पता लिखें" class="w-full bg-[#041d16] border border-emerald-600/70 rounded-xl px-3 py-2 text-xs sm:text-sm text-white focus:outline-none focus:border-amber-400" />
          </div>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
          <div>
            <label class="block text-xs font-bold text-amber-200 mb-1">3. बीमा लेने वाले का नाम (Policyholder Name) *</label>
            <input id="ins-holder-name" type="text" placeholder="व्यक्ति का पूरा नाम" class="w-full bg-[#041d16] border border-emerald-600/70 rounded-xl px-3 py-2 text-xs sm:text-sm text-white focus:outline-none focus:border-amber-400" />
          </div>
          <div>
            <label class="block text-xs font-bold text-amber-200 mb-1">4. व्यक्ति का पता (Policyholder Address) *</label>
            <input id="ins-holder-address" type="text" placeholder="ग्राम / शहर / जिला / राज्य" class="w-full bg-[#041d16] border border-emerald-600/70 rounded-xl px-3 py-2 text-xs sm:text-sm text-white focus:outline-none focus:border-amber-400" />
          </div>
          <div>
            <label class="block text-xs font-bold text-amber-200 mb-1">5. मोबाइल नंबर (Mobile Number) *</label>
            <input id="ins-holder-mobile" type="tel" placeholder="10 अंकों का मोबाइल नंबर" class="w-full bg-[#041d16] border border-emerald-600/70 rounded-xl px-3 py-2 text-xs sm:text-sm text-white focus:outline-none focus:border-amber-400" />
          </div>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-4 gap-3">
          <div>
            <label class="block text-xs font-bold text-amber-200 mb-1">पॉलिसी नंबर / नोट्स</label>
            <input id="ins-policy-no" type="text" placeholder="जैसे: POL-998877" class="w-full bg-[#041d16] border border-emerald-600/70 rounded-xl px-3 py-2 text-xs sm:text-sm text-white focus:outline-none focus:border-amber-400" />
          </div>
          <div>
            <label class="block text-xs font-bold text-amber-200 mb-1">बीमा प्रकार (Category)</label>
            <select id="ins-policy-type" class="w-full bg-[#041d16] border border-emerald-600/70 rounded-xl px-3 py-2 text-xs sm:text-sm text-white focus:outline-none focus:border-amber-400">
              <option value="जीवन बीमा (Life / LIC)">जीवन बीमा (Life / LIC)</option>
              <option value="स्वास्थ्य बीमा (Health)">स्वास्थ्य बीमा (Health)</option>
              <option value="वाहन बीमा (Motor / Vehicle)">वाहन बीमा (Motor / Vehicle)</option>
              <option value="टर्म बीमा (Term Plan)">टर्म बीमा (Term Plan)</option>
              <option value="कृषि / फ़सल बीमा (Crop)">कृषि / फ़सल बीमा (Crop)</option>
              <option value="अन्य सरकारी / निजी बीमा">अन्य सरकारी / निजी बीमा</option>
            </select>
          </div>
          <div>
            <label class="block text-xs font-bold text-amber-200 mb-1">6. बीमा राशि / अमाउंट (₹) *</label>
            <input id="ins-base-amount" type="number" placeholder="0" class="w-full bg-[#041d16] border border-emerald-600/70 rounded-xl px-3 py-2 text-xs sm:text-sm text-amber-300 font-black focus:outline-none focus:border-amber-400" />
          </div>
          <div>
            <label class="block text-xs font-bold text-amber-200 mb-1">7. ब्याज / शुल्क राशि (₹)</label>
            <input id="ins-interest-amount" type="number" value="0" placeholder="0" class="w-full bg-[#041d16] border border-emerald-600/70 rounded-xl px-3 py-2 text-xs sm:text-sm text-lime-300 font-black focus:outline-none focus:border-amber-400" />
          </div>
        </div>

        <div class="flex flex-wrap items-center justify-end gap-2 pt-1">
          <button type="button" onclick="clearInlineInsuranceForm()" class="px-4 py-2.5 rounded-xl bg-emerald-950 border border-emerald-700 text-emerald-200 font-bold text-xs">
            फ़ॉर्म साफ़ करें
          </button>
          <button type="button" onclick="submitInlineInsuranceForm()" class="px-6 py-2.5 rounded-xl gold-pill font-black text-xs sm:text-sm active:scale-95">
            ✅ Submit बीमा पॉलिसी (खाते से नहीं कटेगा)
          </button>
        </div>
      </div>

      <div id="insurance-list-container" class="space-y-3"></div>
    </section>

    <!-- ==================== TAB 5: RATION CATALOG (530 ITEMS WITH CARD PHOTOS) ==================== -->
    <section id="tab-ration" class="hidden px-3 pt-4 space-y-4">
      <div class="bg-[#063b2b] border-2 border-[#d4af37] rounded-2xl p-3.5 shadow-lg space-y-3">
        <div class="flex flex-wrap items-center justify-between gap-2">
          <div>
            <h2 class="text-base font-black text-amber-300">🛒 राशन व रेट फोटो कैटलॉग (530 आइटम)</h2>
            <p class="text-[11px] text-emerald-200">हर कार्ड पर फोटो • एक साथ आइटम जोड़कर स्थायी खाते से काटें व प्रिंट/डाउनलोड करें</p>
          </div>
          <div class="flex gap-1.5">
            <button type="button" onclick="openPrintReport('ration')" class="px-2.5 py-1.5 rounded-xl bg-emerald-950 border border-[#d4af37]/60 text-amber-200 text-xs font-bold">
              🖨️ रेट प्रिंट
            </button>
            <button type="button" onclick="downloadReportFile('ration')" class="px-2.5 py-1.5 rounded-xl bg-emerald-950 border border-[#d4af37]/60 text-lime-300 text-xs font-bold">
              📥 डाउनलोड
            </button>
            <button type="button" onclick="openAddRationItemModal()" class="px-2.5 py-1.5 rounded-xl gold-pill text-xs font-black">
              + आइटम
            </button>
          </div>
        </div>

        <div class="flex gap-1.5 overflow-x-auto pb-1">
          <button type="button" onclick="filterRationCategory('ALL')" id="cat-btn-ALL" class="ration-cat-btn px-3 py-1.5 rounded-xl bg-[#d4af37] text-emerald-950 font-black text-xs shrink-0">सभी (530)</button>
          <button type="button" onclick="filterRationCategory('राशन')" id="cat-btn-राशन" class="ration-cat-btn px-3 py-1.5 rounded-xl bg-emerald-950 border border-[#d4af37]/40 text-emerald-100 font-bold text-xs shrink-0">🌾 राशन</button>
          <button type="button" onclick="filterRationCategory('कॉस्मेटिक')" id="cat-btn-कॉस्मेटिक" class="ration-cat-btn px-3 py-1.5 rounded-xl bg-emerald-950 border border-[#d4af37]/40 text-emerald-100 font-bold text-xs shrink-0">🧴 कॉस्मेटिक</button>
          <button type="button" onclick="filterRationCategory('कपड़ा')" id="cat-btn-कपड़ा" class="ration-cat-btn px-3 py-1.5 rounded-xl bg-emerald-950 border border-[#d4af37]/40 text-emerald-100 font-bold text-xs shrink-0">👕 कपड़ा</button>
        </div>
      </div>

      <div id="ration-cart-bar" class="hidden sticky top-28 z-20 gold-pill rounded-2xl p-3 shadow-2xl border-2 border-white">
        <div class="flex flex-wrap items-center justify-between gap-2">
          <div>
            <div class="text-xs font-black uppercase">🛍️ चुने गए आइटम: <span id="cart-item-count">0</span> | कुल बिल: <span id="cart-total-amount" class="text-base">₹0</span></div>
            <div class="text-[11px] font-bold">एक साथ जोड़ने पर स्थायी खाते से स्वतः घटेगा</div>
          </div>
          <button type="button" onclick="openCartDrawer()" class="px-3 py-1.5 rounded-xl bg-[#063b2b] text-amber-300 font-extrabold text-xs shadow">
            लिस्ट देखें / प्रिंट व डाउनलोड 🖨️📥
          </button>
        </div>
      </div>

      <div id="ration-grid" class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 gap-2.5"></div>
    </section>

    <!-- ==================== TAB 6: BACKUP & JSON RESTORE ==================== -->
    <section id="tab-backup" class="hidden px-3 pt-4 space-y-4">
      <div class="bg-[#063b2b] border-2 border-[#d4af37] rounded-2xl p-4 shadow-lg space-y-3">
        <h2 class="text-base font-black text-amber-300">🗄️ JSON डेटा बैकअप व रिस्टोर</h2>
        <p class="text-xs text-emerald-200 leading-relaxed">
          Raja Babu का पूरा डेटा (₹11,652 PF/आय, 8 दैनिक खर्च, 4 लोन खाते, और 530 आइटम) प्रीलोड है।
        </p>
        <div class="grid grid-cols-1 sm:grid-cols-3 gap-2.5 pt-2">
          <button type="button" onclick="downloadJSONBackup()" class="gold-pill py-3 px-4 rounded-xl font-black text-xs sm:text-sm">
            ⬇️ JSON बैकअप डाउनलोड करें
          </button>
          <label class="cursor-pointer py-3 px-4 rounded-xl bg-emerald-950 border border-[#d4af37] text-amber-200 font-extrabold text-xs sm:text-sm text-center">
            ⬆️ JSON फ़ाइल अपलोड करें
            <input type="file" accept=".json" onchange="uploadJSONBackup(event)" class="hidden" />
          </label>
          <button type="button" onclick="resetToOriginalJSON()" class="py-3 px-4 rounded-xl bg-red-950/90 border border-red-500/60 text-red-200 font-extrabold text-xs sm:text-sm">
            🔄 मूल JSON डेटा रीसेट करें
          </button>
        </div>
      </div>
    </section>

    <!-- BOTTOM NAVIGATION BAR -->
    <nav class="fixed bottom-0 inset-x-0 z-30 bg-[#041e17]/95 backdrop-blur-md border-t-2 border-[#d4af37]/60 px-2 py-1.5 shadow-2xl">
      <div class="max-w-3xl mx-auto grid grid-cols-5 items-end text-center">
        <button type="button" onclick="switchTab('income')" id="nav-income" class="nav-btn flex flex-col items-center py-1 text-emerald-200">
          <div class="w-9 h-9 rounded-xl bg-[#063b2b] border border-[#d4af37]/40 flex items-center justify-center text-base mb-0.5">🏛️</div>
          <span class="text-[10px] font-bold">PF / Govt</span>
        </button>

        <button type="button" onclick="switchTab('expenses')" id="nav-expenses" class="nav-btn flex flex-col items-center py-1 text-emerald-200">
          <div class="w-9 h-9 rounded-xl bg-[#063b2b] border border-[#d4af37]/40 flex items-center justify-center text-base mb-0.5">📖</div>
          <span class="text-[10px] font-bold">खर्च बुक</span>
        </button>

        <button type="button" onclick="switchTab('home')" id="nav-home" class="nav-btn flex flex-col items-center -mt-4">
          <div class="w-14 h-14 rounded-full gold-pill border-4 border-[#041e17] flex items-center justify-center text-2xl shadow-xl mb-0.5">
            🏠
          </div>
          <span class="text-[10px] font-black text-amber-300">होम हब</span>
        </button>

        <button type="button" onclick="switchTab('loans')" id="nav-loans" class="nav-btn relative flex flex-col items-center py-1 text-emerald-200">
          <div class="relative w-9 h-9 rounded-xl bg-[#063b2b] border border-[#d4af37]/40 flex items-center justify-center text-base mb-0.5">
            💰
            <span id="nav-loan-badge" class="absolute -top-1.5 -right-1.5 w-4 h-4 rounded-full bg-red-600 text-[9px] font-black text-white flex items-center justify-center">4</span>
          </div>
          <span class="text-[10px] font-bold">लोन खाता</span>
        </button>

        <button type="button" onclick="switchTab('ration')" id="nav-ration" class="nav-btn relative flex flex-col items-center py-1 text-emerald-200">
          <div class="relative w-9 h-9 rounded-xl bg-[#063b2b] border border-[#d4af37]/40 flex items-center justify-center text-base mb-0.5">
            🧺
            <span id="nav-cart-badge" class="hidden absolute -top-1.5 -right-1.5 w-4 h-4 rounded-full bg-amber-400 text-[9px] font-black text-emerald-950 flex items-center justify-center">0</span>
          </div>
          <span class="text-[10px] font-bold">राशन/फोटो</span>
        </button>
      </div>
    </nav>
  </div>

  <!-- ==================== 4. MODALS ==================== -->

  <!-- PROFILE LANYARD MODAL -->
  <div id="profile-modal" class="hidden fixed inset-0 z-50 bg-black/80 backdrop-blur-sm flex items-center justify-center p-4 overflow-y-auto no-print">
    <div class="w-full max-w-sm relative my-auto">
      <div class="mx-auto w-14 h-6 bg-gradient-to-b from-emerald-500 to-emerald-800 rounded-t-xl border-x-2 border-t-2 border-[#d4af37] flex items-center justify-center">
        <div class="w-6 h-2 bg-black rounded-full"></div>
      </div>

      <div class="bg-gradient-to-b from-[#086349] via-[#063b2b] to-[#04241a] border-2 border-[#d4af37] rounded-3xl p-4 shadow-2xl space-y-3.5">
        <div class="flex items-center gap-3 bg-black/35 p-3 rounded-2xl border border-[#d4af37]/50">
          <div class="relative w-20 h-20 rounded-full border-2 border-[#d4af37] bg-emerald-950 flex items-center justify-center overflow-hidden shrink-0">
            <img id="profile-modal-img" src="" alt="User" class="hidden w-full h-full object-cover" />
            <span id="profile-modal-icon" class="text-4xl">🧔‍♂️</span>
            <label class="cursor-pointer absolute bottom-0 inset-x-0 bg-[#d4af37] text-emerald-950 text-[10px] font-black text-center py-0.5">
              📷 फोटो
              <input type="file" accept="image/*" onchange="updateProfilePhoto(event)" class="hidden" />
            </label>
          </div>
          <div class="flex-1 min-w-0 space-y-1.5">
            <div class="flex items-center justify-between bg-black/50 px-2.5 py-1 rounded-full border border-[#d4af37]/40">
              <span id="profile-name-display" class="text-amber-300 font-black text-sm truncate">Player904730</span>
              <button type="button" onclick="editProfileName()" class="text-xs text-white ml-1">✏️</button>
            </div>
            <div class="flex items-center justify-between bg-black/40 px-2.5 py-1 rounded-full text-xs">
              <span class="text-emerald-200 font-bold">UID: <b id="profile-uid-display" class="text-white">36904730</b></span>
              <button type="button" onclick="copyUID()" class="text-amber-300 text-xs">📋</button>
            </div>
            <div class="flex items-center justify-between bg-black/40 px-2.5 py-1 rounded-full text-xs text-emerald-300 font-bold">
              <span id="profile-phone-display" class="truncate">Bind Phone</span>
              <button type="button" onclick="bindPhoneQuick()" class="text-amber-300 text-xs ml-1">🔗</button>
            </div>
          </div>
        </div>

        <div class="flex items-center justify-between bg-black/35 px-4 py-2 rounded-full border border-[#d4af37]/60">
          <div class="flex items-center gap-2">
            <span class="w-6 h-6 rounded-full gold-pill flex items-center justify-center text-xs font-black">₹</span>
            <span id="profile-baki-display" class="font-black text-white text-base">₹1,731</span>
          </div>
          <span class="px-2.5 py-0.5 rounded-full bg-emerald-950 border border-[#d4af37] text-amber-300 text-xs font-black">VIP 0</span>
        </div>

        <div class="bg-black/35 border border-[#d4af37]/50 rounded-2xl p-2.5 space-y-2">
          <div class="text-center text-xs font-black text-amber-300 tracking-wide">Backpack</div>
          <div id="backpack-vip-grid" class="grid grid-cols-4 gap-1.5 text-center"></div>
        </div>

        <div class="grid grid-cols-2 gap-2.5 pt-1">
          <button type="button" onclick="closeProfileModal(); openAuthScreen('login')" class="py-2.5 rounded-xl bg-gradient-to-b from-amber-400 to-amber-600 text-emerald-950 font-black text-xs shadow border border-amber-200">
            🔐 Login / Register
          </button>
          <button type="button" onclick="logoutUser()" class="py-2.5 rounded-xl bg-gradient-to-b from-red-500 to-red-700 text-white font-black text-xs shadow border border-red-300">
            🚪 Logout
          </button>
        </div>

        <button type="button" onclick="closeProfileModal()" class="w-full text-center text-xs font-extrabold text-amber-200 underline pt-1">
          TAP TO CLOSE
        </button>
      </div>
    </div>
  </div>

  <!-- ADD / EDIT EXPENSE MODAL -->
  <div id="expense-modal" class="hidden fixed inset-0 z-50 bg-black/80 backdrop-blur-sm flex items-center justify-center p-4 no-print">
    <div class="w-full max-w-md bg-[#063b2b] border-2 border-[#d4af37] rounded-3xl p-5 shadow-2xl space-y-3">
      <div class="flex items-center justify-between border-b border-emerald-800 pb-2">
        <h3 id="expense-modal-title" class="text-base font-black text-amber-300">+ नया दैनिक खर्च जोड़ें</h3>
        <button type="button" onclick="closeExpenseModal()" class="text-amber-300 font-black text-lg">✕</button>
      </div>
      <input type="hidden" id="exp-edit-id" />
      <div class="grid grid-cols-2 gap-2.5">
        <div>
          <label class="block text-xs text-emerald-200 font-bold mb-1">तारीख</label>
          <input id="exp-date" type="date" class="w-full bg-[#041d16] border border-[#d4af37]/50 rounded-xl px-3 py-2 text-xs text-white" />
        </div>
        <div>
          <label class="block text-xs text-emerald-200 font-bold mb-1">राशि (₹)</label>
          <input id="exp-amount" type="number" placeholder="0" class="w-full bg-[#041d16] border border-[#d4af37]/50 rounded-xl px-3 py-2 text-xs text-amber-300 font-black" />
        </div>
      </div>
      <div class="grid grid-cols-2 gap-2.5">
        <div>
          <label class="block text-xs text-emerald-200 font-bold mb-1">खर्च करने वाला</label>
          <input id="exp-spender" type="text" value="Raja Babu" class="w-full bg-[#041d16] border border-[#d4af37]/50 rounded-xl px-3 py-2 text-xs text-white" />
        </div>
        <div>
          <label class="block text-xs text-emerald-200 font-bold mb-1">किसको दिया / स्थान</label>
          <input id="exp-paidto" type="text" placeholder="दुकान / व्यक्ति" class="w-full bg-[#041d16] border border-[#d4af37]/50 rounded-xl px-3 py-2 text-xs text-white" />
        </div>
      </div>
      <div>
        <label class="block text-xs text-emerald-200 font-bold mb-1">सामान / उद्देश्य</label>
        <input id="exp-purpose" type="text" placeholder="जैसे: राशन, रिचार्ज, शॉपिंग..." class="w-full bg-[#041d16] border border-[#d4af37]/50 rounded-xl px-3 py-2 text-xs text-white" />
      </div>
      <div class="flex gap-2 pt-1">
        <button type="button" onclick="closeExpenseModal()" class="flex-1 py-2.5 rounded-xl bg-emerald-950 border border-emerald-700 text-emerald-200 font-bold text-xs">रद्द करें</button>
        <button type="button" onclick="saveExpense()" class="flex-1 py-2.5 rounded-xl gold-pill font-black text-xs">सेव करें</button>
      </div>
    </div>
  </div>

  <!-- ADD / EDIT INCOME (PF OR GOVERNMENT ACCOUNT) MODAL -->
  <div id="income-modal" class="hidden fixed inset-0 z-50 bg-black/80 backdrop-blur-sm flex items-center justify-center p-4 no-print">
    <div class="w-full max-w-md bg-[#063b2b] border-2 border-[#d4af37] rounded-3xl p-5 shadow-2xl space-y-3.5">
      <div class="flex items-center justify-between border-b border-emerald-800 pb-2">
        <h3 id="income-modal-title" class="text-base font-black text-amber-300">+ PF / Government खाता में पैसा जोड़ें</h3>
        <button type="button" onclick="closeIncomeModal()" class="text-amber-300 font-black text-lg">✕</button>
      </div>
      <input type="hidden" id="inc-edit-id" />
      <div>
        <label class="block text-xs text-emerald-200 font-bold mb-1">खाता चुनें (PF या Government)</label>
        <select id="inc-account-type" class="w-full bg-[#041d16] border border-[#d4af37]/60 rounded-xl px-3 py-2 text-xs text-amber-300 font-black">
          <option value="PF">🏛️ PF खाता (PF Account)</option>
          <option value="GOVERNMENT">🇮🇳 Government खाता (Government Account)</option>
        </select>
      </div>
      <div class="grid grid-cols-2 gap-2.5">
        <div>
          <label class="block text-xs text-emerald-200 font-bold mb-1">तारीख</label>
          <input id="inc-date" type="date" class="w-full bg-[#041d16] border border-[#d4af37]/50 rounded-xl px-3 py-2 text-xs text-white" />
        </div>
        <div>
          <label class="block text-xs text-emerald-200 font-bold mb-1">सैलरी / आय / राशि (₹)</label>
          <input id="inc-salary" type="number" placeholder="0" class="w-full bg-[#041d16] border border-[#d4af37]/50 rounded-xl px-3 py-2 text-xs text-amber-300 font-black" />
        </div>
      </div>
      <div class="grid grid-cols-2 gap-2.5">
        <div>
          <label class="block text-xs text-emerald-200 font-bold mb-1">PF / Govt अतिरिक्त अमाउंट (₹)</label>
          <input id="inc-pfamount" type="number" value="0" class="w-full bg-[#041d16] border border-[#d4af37]/50 rounded-xl px-3 py-2 text-xs text-amber-300 font-black" />
        </div>
        <div>
          <label class="block text-xs text-emerald-200 font-bold mb-1">व्यक्ति का नाम</label>
          <input id="inc-person" type="text" value="Raja babu" class="w-full bg-[#041d16] border border-[#d4af37]/50 rounded-xl px-3 py-2 text-xs text-white" />
        </div>
      </div>
      <div>
        <label class="block text-xs text-emerald-200 font-bold mb-1">कंपनी / विभाग का नाम</label>
        <input id="inc-company" type="text" value="HIREZY INNOVATIONS PRIVATE LIMITED" class="w-full bg-[#041d16] border border-[#d4af37]/50 rounded-xl px-3 py-2 text-xs text-white" />
      </div>
      <div class="grid grid-cols-2 gap-2.5">
        <div>
          <label class="block text-xs text-emerald-200 font-bold mb-1">बैंक / Govt खाता नंबर</label>
          <input id="inc-bank" type="text" value="0000" class="w-full bg-[#041d16] border border-[#d4af37]/50 rounded-xl px-3 py-2 text-xs text-white" />
        </div>
        <div>
          <label class="block text-xs text-emerald-200 font-bold mb-1">PF / योजना नंबर</label>
          <input id="inc-pfno" type="text" value="00000" class="w-full bg-[#041d16] border border-[#d4af37]/50 rounded-xl px-3 py-2 text-xs text-white" />
        </div>
      </div>
      <div class="flex gap-2 pt-1">
        <button type="button" onclick="closeIncomeModal()" class="flex-1 py-2.5 rounded-xl bg-emerald-950 border border-emerald-700 text-emerald-200 font-bold text-xs">रद्द करें</button>
        <button type="button" onclick="saveIncome()" class="flex-1 py-2.5 rounded-xl gold-pill font-black text-xs">पूल में सेव करें</button>
      </div>
    </div>
  </div>

  <!-- ADD / EDIT LOAN MODAL -->
  <div id="loan-modal" class="hidden fixed inset-0 z-50 bg-black/80 backdrop-blur-sm flex items-center justify-center p-4 no-print">
    <div class="w-full max-w-md bg-[#063b2b] border-2 border-[#d4af37] rounded-3xl p-5 shadow-2xl space-y-3">
      <div class="flex items-center justify-between border-b border-emerald-800 pb-2">
        <h3 id="loan-modal-title" class="text-base font-black text-amber-300">+ नया लोन प्रोफ़ाइल रजिस्टर करें</h3>
        <button type="button" onclick="closeLoanModal()" class="text-amber-300 font-black text-lg">✕</button>
      </div>
      <input type="hidden" id="ln-edit-id" />
      <div>
        <label class="block text-xs text-emerald-200 font-bold mb-1">नाम</label>
        <input id="ln-name" type="text" placeholder="पूरा नाम लिखें" class="w-full bg-[#041d16] border border-[#d4af37]/50 rounded-xl px-3 py-2 text-xs text-white" />
      </div>
      <div class="grid grid-cols-2 gap-2.5">
        <div>
          <label class="block text-xs text-emerald-200 font-bold mb-1">मोबाइल</label>
          <input id="ln-mobile" type="tel" placeholder="0000000000" class="w-full bg-[#041d16] border border-[#d4af37]/50 rounded-xl px-3 py-2 text-xs text-white" />
        </div>
        <div>
          <label class="block text-xs text-emerald-200 font-bold mb-1">मूलधन (₹)</label>
          <input id="ln-amount" type="number" placeholder="0" class="w-full bg-[#041d16] border border-[#d4af37]/50 rounded-xl px-3 py-2 text-xs text-amber-300 font-black" />
        </div>
      </div>
      <div class="grid grid-cols-2 gap-2.5">
        <div>
          <label class="block text-xs text-emerald-200 font-bold mb-1">प्रकार</label>
          <select id="ln-type" class="w-full bg-[#041d16] border border-[#d4af37]/50 rounded-xl px-3 py-2 text-xs text-white">
            <option value="सामाजिक">सामाजिक</option>
            <option value="फ़ैमिली">फ़ैमिली</option>
          </select>
        </div>
        <div>
          <label class="block text-xs text-emerald-200 font-bold mb-1">ब्याज दर (%)</label>
          <input id="ln-rate" type="number" step="0.5" value="5" class="w-full bg-[#041d16] border border-[#d4af37]/50 rounded-xl px-3 py-2 text-xs text-white" />
        </div>
      </div>
      <div>
        <label class="block text-xs text-emerald-200 font-bold mb-1">पता</label>
        <input id="ln-address" type="text" placeholder="पता लिखें" class="w-full bg-[#041d16] border border-[#d4af37]/50 rounded-xl px-3 py-2 text-xs text-white" />
      </div>
      <div class="bg-emerald-950/90 p-2.5 rounded-xl border border-[#d4af37]/40 text-[11px] text-amber-200 font-bold">
        ℹ️ रजिस्टर करते समय स्थायी खाते से नहीं कटेगा। ब्याज / मूलधन जमा या बकाया भरने पर कटेगा।
      </div>
      <div class="flex gap-2 pt-1">
        <button type="button" onclick="closeLoanModal()" class="flex-1 py-2.5 rounded-xl bg-emerald-950 border border-emerald-700 text-emerald-200 font-bold text-xs">रद्द करें</button>
        <button type="button" onclick="saveLoan()" class="flex-1 py-2.5 rounded-xl gold-pill font-black text-xs">सेव करें</button>
      </div>
    </div>
  </div>

  <!-- LOAN ACTION MODAL (+ ब्याज, + लोन जोड़ें, मूलधन जमा) -->
  <div id="loan-action-modal" class="hidden fixed inset-0 z-50 bg-black/80 backdrop-blur-sm flex items-center justify-center p-4 no-print">
    <div class="w-full max-w-md bg-[#063b2b] border-2 border-[#d4af37] rounded-3xl p-5 shadow-2xl space-y-3.5">
      <div class="flex items-center justify-between border-b border-emerald-800 pb-2">
        <h3 id="loan-action-title" class="text-base font-black text-amber-300">लोन कार्रवाई</h3>
        <button type="button" onclick="closeLoanActionModal()" class="text-amber-300 font-black text-lg">✕</button>
      </div>
      <input type="hidden" id="la-loan-id" />
      <input type="hidden" id="la-type" />
      <div id="la-borrower-summary" class="bg-emerald-950/90 border border-[#d4af37]/40 rounded-2xl p-3 text-xs space-y-1"></div>

      <div id="la-rate-box" class="hidden bg-amber-500/10 border border-amber-400/50 rounded-2xl p-3 space-y-2">
        <div class="flex items-center justify-between gap-2">
          <label class="text-xs text-amber-200 font-bold">ब्याज दर (%)</label>
          <input id="la-new-rate" type="number" step="0.5" class="w-24 bg-[#041d16] border border-[#d4af37]/60 rounded-xl px-2.5 py-1 text-xs text-amber-300 font-black text-right" />
          <button type="button" onclick="autoCalcMonthlyInterest()" class="px-2.5 py-1 rounded-xl gold-pill text-[11px] font-black">ऑटो हिसाब</button>
        </div>
      </div>

      <div class="grid grid-cols-2 gap-2.5">
        <div>
          <label class="block text-xs text-emerald-200 font-bold mb-1">तारीख</label>
          <input id="la-date" type="date" class="w-full bg-[#041d16] border border-[#d4af37]/50 rounded-xl px-3 py-2 text-xs text-white" />
        </div>
        <div>
          <label id="la-amount-label" class="block text-xs text-amber-200 font-bold mb-1">राशि (₹)</label>
          <input id="la-amount" type="number" placeholder="0" class="w-full bg-[#041d16] border border-[#d4af37]/50 rounded-xl px-3 py-2 text-xs text-amber-300 font-black" />
        </div>
      </div>
      <div>
        <label class="block text-xs text-emerald-200 font-bold mb-1">विवरण / नोट</label>
        <input id="la-remark" type="text" placeholder="जैसे: दिसंबर किस्त / ब्याज..." class="w-full bg-[#041d16] border border-[#d4af37]/50 rounded-xl px-3 py-2 text-xs text-white" />
      </div>
      <div id="la-pf-notice" class="hidden bg-amber-500/15 border border-[#d4af37] rounded-xl p-2.5 text-[11px] text-amber-200 font-bold">
        ⚡ यह राशि सीधे आपके स्थायी खाते से घटेगी।
      </div>
      <div class="flex gap-2 pt-1">
        <button type="button" onclick="closeLoanActionModal()" class="flex-1 py-2.5 rounded-xl bg-emerald-950 border border-emerald-700 text-emerald-200 font-bold text-xs">रद्द करें</button>
        <button type="button" id="la-submit-btn" onclick="submitLoanAction()" class="flex-1 py-2.5 rounded-xl gold-pill font-black text-xs">पुष्टि करें</button>
      </div>
    </div>
  </div>

  <!-- ADD / EDIT INSURANCE POLICY MODAL -->
  <div id="insurance-modal" class="hidden fixed inset-0 z-50 bg-black/80 backdrop-blur-sm flex items-center justify-center p-4 overflow-y-auto no-print">
    <div class="w-full max-w-lg bg-[#063b2b] border-2 border-[#d4af37] rounded-3xl p-5 shadow-2xl space-y-3 my-auto">
      <div class="flex items-center justify-between border-b border-emerald-800 pb-2">
        <h3 id="insurance-modal-title" class="text-base font-black text-amber-300">🛡️ बीमा पॉलिसी पंजीकरण (सरकारी फ़ॉर्म)</h3>
        <button type="button" onclick="closeInsuranceModal()" class="text-amber-300 font-black text-lg">✕</button>
      </div>
      <input type="hidden" id="ins-edit-id" />

      <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
        <div>
          <label class="block text-xs text-amber-200 font-bold mb-1">बीमा कंपनी का नाम *</label>
          <input id="m-ins-company-name" type="text" placeholder="कंपनी का नाम" class="w-full bg-[#041d16] border border-[#d4af37]/50 rounded-xl px-3 py-2 text-xs text-white" />
        </div>
        <div>
          <label class="block text-xs text-amber-200 font-bold mb-1">बीमा कंपनी का पता *</label>
          <input id="m-ins-company-address" type="text" placeholder="कंपनी का पता" class="w-full bg-[#041d16] border border-[#d4af37]/50 rounded-xl px-3 py-2 text-xs text-white" />
        </div>
      </div>

      <div class="grid grid-cols-1 sm:grid-cols-3 gap-2.5">
        <div>
          <label class="block text-xs text-amber-200 font-bold mb-1">बीमा लेने वाले का नाम *</label>
          <input id="m-ins-holder-name" type="text" placeholder="व्यक्ति का नाम" class="w-full bg-[#041d16] border border-[#d4af37]/50 rounded-xl px-3 py-2 text-xs text-white" />
        </div>
        <div>
          <label class="block text-xs text-amber-200 font-bold mb-1">व्यक्ति का पता *</label>
          <input id="m-ins-holder-address" type="text" placeholder="व्यक्ति का पता" class="w-full bg-[#041d16] border border-[#d4af37]/50 rounded-xl px-3 py-2 text-xs text-white" />
        </div>
        <div>
          <label class="block text-xs text-amber-200 font-bold mb-1">मोबाइल नंबर *</label>
          <input id="m-ins-holder-mobile" type="tel" placeholder="10 अंक मोबाइल" class="w-full bg-[#041d16] border border-[#d4af37]/50 rounded-xl px-3 py-2 text-xs text-white" />
        </div>
      </div>

      <div class="grid grid-cols-2 sm:grid-cols-4 gap-2.5">
        <div>
          <label class="block text-xs text-amber-200 font-bold mb-1">पॉलिसी नंबर / नोट</label>
          <input id="m-ins-policy-no" type="text" placeholder="POL-101" class="w-full bg-[#041d16] border border-[#d4af37]/50 rounded-xl px-3 py-2 text-xs text-white" />
        </div>
        <div>
          <label class="block text-xs text-amber-200 font-bold mb-1">बीमा प्रकार</label>
          <select id="m-ins-policy-type" class="w-full bg-[#041d16] border border-[#d4af37]/50 rounded-xl px-2 py-2 text-xs text-white">
            <option value="जीवन बीमा (Life / LIC)">जीवन बीमा (Life / LIC)</option>
            <option value="स्वास्थ्य बीमा (Health)">स्वास्थ्य बीमा (Health)</option>
            <option value="वाहन बीमा (Motor / Vehicle)">वाहन बीमा (Motor / Vehicle)</option>
            <option value="टर्म बीमा (Term Plan)">टर्म बीमा (Term Plan)</option>
            <option value="कृषि / फ़सल बीमा (Crop)">कृषि / फ़सल बीमा (Crop)</option>
            <option value="अन्य सरकारी / निजी बीमा">अन्य सरकारी / निजी बीमा</option>
          </select>
        </div>
        <div>
          <label class="block text-xs text-amber-200 font-bold mb-1">बीमा अमाउंट (₹) *</label>
          <input id="m-ins-base-amount" type="number" placeholder="0" class="w-full bg-[#041d16] border border-[#d4af37]/50 rounded-xl px-3 py-2 text-xs text-amber-300 font-black" />
        </div>
        <div>
          <label class="block text-xs text-amber-200 font-bold mb-1">ब्याज / शुल्क (₹)</label>
          <input id="m-ins-interest-amount" type="number" value="0" class="w-full bg-[#041d16] border border-[#d4af37]/50 rounded-xl px-3 py-2 text-xs text-lime-300 font-black" />
        </div>
      </div>

      <div class="bg-emerald-950/90 p-2.5 rounded-xl border border-lime-400/40 text-[11px] text-lime-200 font-bold">
        ℹ️ Submit करने पर खाते से राशि नहीं कटेगी। EMI भरने पर ही खर्च जुड़ेगा और स्थायी खाते से कटेगा।
      </div>

      <div class="flex gap-2 pt-1">
        <button type="button" onclick="closeInsuranceModal()" class="flex-1 py-2.5 rounded-xl bg-emerald-950 border border-emerald-700 text-emerald-200 font-bold text-xs">रद्द करें</button>
        <button type="button" onclick="saveInsuranceModal()" class="flex-1 py-2.5 rounded-xl gold-pill font-black text-xs">Submit पॉलिसी</button>
      </div>
    </div>
  </div>

  <!-- INSURANCE EMI PAYMENT MODAL -->
  <div id="insurance-emi-modal" class="hidden fixed inset-0 z-50 bg-black/80 backdrop-blur-sm flex items-center justify-center p-4 no-print">
    <div class="w-full max-w-md bg-[#063b2b] border-2 border-[#d4af37] rounded-3xl p-5 shadow-2xl space-y-3.5">
      <div class="flex items-center justify-between border-b border-emerald-800 pb-2">
        <h3 class="text-base font-black text-amber-300">💳 बीमा EMI / किस्त भरें</h3>
        <button type="button" onclick="closeInsuranceEmiModal()" class="text-amber-300 font-black text-lg">✕</button>
      </div>
      <input type="hidden" id="iemi-policy-id" />
      <div id="iemi-policy-summary" class="bg-emerald-950/90 border border-[#d4af37]/40 rounded-2xl p-3 text-xs space-y-1"></div>

      <div class="grid grid-cols-2 gap-2.5">
        <div>
          <label class="block text-xs text-emerald-200 font-bold mb-1">किस्त तारीख</label>
          <input id="iemi-date" type="date" class="w-full bg-[#041d16] border border-[#d4af37]/50 rounded-xl px-3 py-2 text-xs text-white" />
        </div>
        <div>
          <label class="block text-xs text-amber-200 font-bold mb-1">EMI / किस्त राशि (₹) *</label>
          <input id="iemi-amount" type="number" placeholder="0" class="w-full bg-[#041d16] border border-[#d4af37]/50 rounded-xl px-3 py-2 text-xs text-amber-300 font-black" />
        </div>
      </div>

      <div class="grid grid-cols-2 gap-2.5">
        <div>
          <label class="block text-xs text-emerald-200 font-bold mb-1">किस्त में ब्याज हिस्सा (₹)</label>
          <input id="iemi-interest" type="number" value="0" class="w-full bg-[#041d16] border border-[#d4af37]/50 rounded-xl px-3 py-2 text-xs text-lime-300 font-black" />
        </div>
        <div>
          <label class="block text-xs text-emerald-200 font-bold mb-1">रसीद / किस्त नंबर</label>
          <input id="iemi-receipt-no" type="text" placeholder="जैसे: EMI-01" class="w-full bg-[#041d16] border border-[#d4af37]/50 rounded-xl px-3 py-2 text-xs text-white" />
        </div>
      </div>

      <div id="iemi-deduct-notice" class="bg-amber-500/15 border border-[#d4af37] rounded-xl p-2.5 text-[11px] text-amber-200 font-bold">
        ⚡ यह EMI राशि दैनिक खर्च में जुड़ेगी और आपके स्थायी खाते से कटेगी।
      </div>

      <div class="flex gap-2 pt-1">
        <button type="button" onclick="closeInsuranceEmiModal()" class="flex-1 py-2.5 rounded-xl bg-emerald-950 border border-emerald-700 text-emerald-200 font-bold text-xs">रद्द करें</button>
        <button type="button" onclick="submitInsuranceEmiPayment()" class="flex-1 py-2.5 rounded-xl gold-pill font-black text-xs">EMI जमा करें व खर्च काटें</button>
      </div>
    </div>
  </div>

  <!-- RATION CART DRAWER MODAL -->
  <div id="cart-modal" class="hidden fixed inset-0 z-50 bg-black/80 backdrop-blur-sm flex items-end sm:items-center justify-center p-0 sm:p-4 no-print">
    <div class="w-full max-w-lg bg-[#063b2b] border-2 border-[#d4af37] rounded-t-3xl sm:rounded-3xl p-5 shadow-2xl space-y-3.5 max-h-[88vh] flex flex-col">
      <div class="flex items-center justify-between border-b border-emerald-800 pb-2.5">
        <div>
          <h3 class="text-base font-black text-amber-300">🛍️ राशन शॉपिंग लिस्ट व बिल</h3>
          <p class="text-[11px] text-emerald-200">चेकआउट करने पर खर्च जुड़ेगा और स्थायी खाते से कटेगा</p>
        </div>
        <button type="button" onclick="closeCartDrawer()" class="text-amber-300 font-black text-lg">✕</button>
      </div>

      <div id="cart-items-list" class="flex-1 overflow-y-auto space-y-2 pr-1"></div>

      <div class="border-t border-emerald-800 pt-3 space-y-2.5">
        <div class="flex items-center justify-between text-sm font-black">
          <span class="text-emerald-200">कुल राशन बिल:</span>
          <span id="cart-modal-total" class="text-xl text-amber-300">₹0</span>
        </div>
        <div class="grid grid-cols-2 sm:grid-cols-4 gap-2">
          <button type="button" onclick="clearCart()" class="py-2.5 rounded-xl bg-red-950/90 border border-red-500/60 text-red-200 font-bold text-xs">कार्ट साफ़</button>
          <button type="button" onclick="downloadCurrentCartBill()" class="py-2.5 rounded-xl bg-emerald-950 border border-[#d4af37] text-lime-300 font-extrabold text-xs">📥 डाउनलोड</button>
          <button type="button" onclick="checkoutAndPrintRationCart()" class="col-span-2 py-2.5 rounded-xl gold-pill font-black text-xs">🖨️ खर्च काटें व प्रिंट आउट करें</button>
        </div>
      </div>
    </div>
  </div>

  <!-- ADD RATION ITEM MODAL -->
  <div id="add-ration-modal" class="hidden fixed inset-0 z-50 bg-black/80 backdrop-blur-sm flex items-center justify-center p-4 no-print">
    <div class="w-full max-w-md bg-[#063b2b] border-2 border-[#d4af37] rounded-3xl p-5 shadow-2xl space-y-3">
      <div class="flex items-center justify-between border-b border-emerald-800 pb-2">
        <h3 class="text-base font-black text-amber-300">+ नया राशन कार्ड जोड़ें</h3>
        <button type="button" onclick="closeAddRationModal()" class="text-amber-300 font-black text-lg">✕</button>
      </div>
      <div>
        <label class="block text-xs text-emerald-200 font-bold mb-1">आइटम का नाम</label>
        <input id="new-shp-name" type="text" placeholder="जैसे: बासमती चावल 5 kg" class="w-full bg-[#041d16] border border-[#d4af37]/50 rounded-xl px-3 py-2 text-xs text-white" />
      </div>
      <div class="grid grid-cols-3 gap-2">
        <div>
          <label class="block text-xs text-emerald-200 font-bold mb-1">श्रेणी</label>
          <select id="new-shp-cat" class="w-full bg-[#041d16] border border-[#d4af37]/50 rounded-xl px-2 py-2 text-xs text-white">
            <option value="राशन">राशन</option>
            <option value="कॉस्मेटिक">कॉस्मेटिक</option>
            <option value="कपड़ा">कपड़ा</option>
          </select>
        </div>
        <div>
          <label class="block text-xs text-emerald-200 font-bold mb-1">MRP (₹)</label>
          <input id="new-shp-mrp" type="number" placeholder="100" class="w-full bg-[#041d16] border border-[#d4af37]/50 rounded-xl px-2 py-2 text-xs text-white" />
        </div>
        <div>
          <label class="block text-xs text-emerald-200 font-bold mb-1">रेट (₹)</label>
          <input id="new-shp-rate" type="number" placeholder="85" class="w-full bg-[#041d16] border border-[#d4af37]/50 rounded-xl px-2 py-2 text-xs text-amber-300 font-black" />
        </div>
      </div>
      <div class="flex gap-2 pt-1">
        <button type="button" onclick="closeAddRationModal()" class="flex-1 py-2.5 rounded-xl bg-emerald-950 border border-emerald-700 text-emerald-200 font-bold text-xs">रद्द करें</button>
        <button type="button" onclick="saveNewRationItem()" class="flex-1 py-2.5 rounded-xl gold-pill font-black text-xs">कार्ड जोड़ें</button>
      </div>
    </div>
  </div>

  <!-- CAMERA CAPTURE MODAL -->
  <div id="camera-modal" class="hidden fixed inset-0 z-50 bg-black/85 backdrop-blur-sm flex items-center justify-center p-4 no-print">
    <div class="w-full max-w-md bg-[#063b2b] border-2 border-[#d4af37] rounded-3xl p-5 shadow-2xl space-y-3.5">
      <div class="flex items-center justify-between border-b border-emerald-800 pb-2">
        <h3 class="text-base font-black text-amber-300">📷 कैमरा / फ़ोटो कैप्चर</h3>
        <button type="button" onclick="closeCameraModal()" class="text-amber-300 font-black text-lg">✕</button>
      </div>
      <div class="relative w-full h-56 bg-black rounded-2xl border border-[#d4af37]/50 overflow-hidden flex items-center justify-center">
        <video id="camera-video" autoplay playsinline class="hidden w-full h-full object-cover"></video>
        <img id="camera-preview" src="" alt="Preview" class="hidden w-full h-full object-cover" />
        <div id="camera-placeholder" class="text-center px-4 space-y-1">
          <div class="text-3xl">📸</div>
          <div class="text-xs text-emerald-200 font-semibold">कैमरा चालू करें या गैलरी से फ़ोटो चुनें</div>
        </div>
      </div>
      <div class="grid grid-cols-3 gap-2">
        <button type="button" onclick="startDeviceCamera()" class="py-2 rounded-xl bg-emerald-800 border border-[#d4af37]/50 text-white font-bold text-xs">कैमरा ऑन</button>
        <button type="button" onclick="captureCameraFrame()" class="py-2 rounded-xl gold-pill font-black text-xs">फ़ोटो खींचें</button>
        <label class="cursor-pointer py-2 rounded-xl bg-emerald-950 border border-[#d4af37]/50 text-amber-200 font-bold text-xs text-center">
          गैलरी
          <input type="file" accept="image/*" capture="environment" onchange="handleCameraFileUpload(event)" class="hidden" />
        </label>
      </div>
    </div>
  </div>

  <!-- PRINT & DOWNLOAD PREVIEW MODAL -->
  <div id="print-preview-modal" class="hidden fixed inset-0 z-50 bg-black/90 backdrop-blur-sm flex flex-col p-3 sm:p-6 no-print">
    <div class="max-w-3xl w-full mx-auto bg-white text-black rounded-2xl shadow-2xl flex flex-col max-h-full overflow-hidden border-2 border-[#d4af37]">
      <div class="bg-[#063b2b] text-white px-4 py-3 flex flex-wrap items-center justify-between gap-2">
        <span id="print-preview-title" class="text-xs sm:text-sm font-black text-amber-300 truncate">🖨️ प्रिंट व डाउनलोड प्रीव्यू</span>
        <div class="flex items-center gap-2 shrink-0">
          <button type="button" onclick="downloadCurrentPreviewHTML()" class="px-3 py-1.5 rounded-xl bg-emerald-500 text-emerald-950 font-black text-xs">
            📥 Download
          </button>
          <button type="button" onclick="executeNativeWindowPrint()" class="px-4 py-1.5 rounded-xl gold-pill font-black text-xs">
            🖨️ Print Out
          </button>
          <button type="button" onclick="closePrintPreviewModal()" class="px-3 py-1.5 rounded-xl bg-red-600 text-white font-bold text-xs">
            ✕ बंद
          </button>
        </div>
      </div>
      <div id="print-preview-body" class="flex-1 overflow-y-auto p-4 sm:p-6 bg-white text-black"></div>
    </div>
  </div>

  <!-- TOAST MESSAGE BOX -->
  <div id="toast-box" class="hidden fixed top-20 left-1/2 -translate-x-1/2 z-50 bg-[#063b2b] border-2 border-[#d4af37] text-amber-200 px-4 py-2.5 rounded-2xl shadow-2xl text-xs sm:text-sm font-extrabold text-center max-w-xs sm:max-w-md no-print"></div>

  <!-- PRINT AREA -->
  <div id="print-area" class="hidden bg-white text-black p-6"></div>

  <!-- PAINT / RECEIPT CANVAS -->
  <canvas id="receipt-canvas" width="720" height="900" class="hidden"></canvas>

  <!-- ==================== 5. APPLICATION SCRIPT ==================== -->
  <script>
    /* Formatting & Safe Escaping Helpers */
    function formatINR(num) {
      const n = Number(num) || 0;
      const sign = n < 0 ? "-" : "";
      return sign + "₹" + Math.abs(Math.round(n)).toLocaleString("en-IN");
    }

    function escapeHTML(str) {
      return String(str == null ? "" : str)
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;")
        .replace(/'/g, "&#39;");
    }

    let toastTimer = null;
    function showToast(msg) {
      try {
        const box = document.getElementById("toast-box");
        if (!box) return;
        box.textContent = String(msg || "");
        box.classList.remove("hidden");
        if (toastTimer) clearTimeout(toastTimer);
        toastTimer = setTimeout(function () {
          box.classList.add("hidden");
        }, 3000);
      } catch (e) {}
    }

    /* Safe Bell + Hindi Welcome Speech Engine */
    const soundEngine = (function () {
      let enabled = true;
      let ctx = null;
      let isSpeakingActive = false;
      let speechStartedOnce = false;
      let onSpeechCompleteCallback = null;

      function getCtx() {
        try {
          if (!enabled) return null;
          const AudioCtx = window.AudioContext || window.webkitAudioContext;
          if (!AudioCtx) return null;
          if (!ctx) ctx = new AudioCtx();
          if (ctx.state === "suspended") {
            ctx.resume().catch(function () {});
          }
          return ctx;
        } catch (e) {
          return null;
        }
      }

      function playTap() {
        try {
          const ac = getCtx();
          if (!ac) return;
          const osc = ac.createOscillator();
          const gain = ac.createGain();
          osc.type = "triangle";
          osc.frequency.setValueAtTime(640, ac.currentTime);
          osc.frequency.exponentialRampToValueAtTime(320, ac.currentTime + 0.05);
          gain.gain.setValueAtTime(0.08, ac.currentTime);
          gain.gain.exponentialRampToValueAtTime(0.001, ac.currentTime + 0.05);
          osc.connect(gain);
          gain.connect(ac.destination);
          osc.start();
          osc.stop(ac.currentTime + 0.055);
        } catch (e) {}
      }

      function playBellChime() {
        try {
          const ac = getCtx();
          if (!ac) return;
          const notes = [659.25, 880.0, 1174.66, 1318.51];
          notes.forEach(function (freq, idx) {
            const osc = ac.createOscillator();
            const gain = ac.createGain();
            const start = ac.currentTime + idx * 0.12;
            osc.type = "sine";
            osc.frequency.setValueAtTime(freq, start);
            gain.gain.setValueAtTime(0.001, start);
            gain.gain.linearRampToValueAtTime(0.11, start + 0.02);
            gain.gain.exponentialRampToValueAtTime(0.001, start + 0.48);
            osc.connect(gain);
            gain.connect(ac.destination);
            osc.start(start);
            osc.stop(start + 0.5);
          });
        } catch (e) {}
      }

      function finishSpeaking() {
        isSpeakingActive = false;
        if (typeof onSpeechCompleteCallback === "function") {
          const cb = onSpeechCompleteCallback;
          onSpeechCompleteCallback = null;
          try {
            cb();
          } catch (e) {}
        }
      }

      function pickHindiVoice() {
        try {
          if (!window.speechSynthesis || typeof window.speechSynthesis.getVoices !== "function") return null;
          const voices = window.speechSynthesis.getVoices() || [];
          if (!voices.length) return null;
          return (
            voices.find(function (v) { return /hi[-_]?IN/i.test(v.lang || ""); }) ||
            voices.find(function (v) { return /^hi\b/i.test(v.lang || ""); }) ||
            voices.find(function (v) { return /hindi/i.test(v.name || ""); }) ||
            null
          );
        } catch (e) {
          return null;
        }
      }

      function speakWelcome(force, onComplete) {
        if (typeof onComplete === "function") {
          onSpeechCompleteCallback = onComplete;
        }
        try {
          if (!enabled) {
            finishSpeaking();
            return;
          }
          if (speechStartedOnce && !force) {
            if (!isSpeakingActive) finishSpeaking();
            return;
          }
          if (typeof window.speechSynthesis === "undefined" || typeof SpeechSynthesisUtterance === "undefined") {
            finishSpeaking();
            return;
          }
          window.speechSynthesis.cancel();
          const utter = new SpeechSynthesisUtterance("स्वागत है राजा बाबू डिजिटल खाता में");
          const hindiVoice = pickHindiVoice();
          if (hindiVoice) {
            utter.voice = hindiVoice;
          }
          utter.lang = "hi-IN";
          utter.rate = 0.94;
          utter.pitch = 1.04;
          speechStartedOnce = true;
          let didStartSpoken = false;

          utter.onstart = function () {
            didStartSpoken = true;
            isSpeakingActive = true;
          };
          utter.onend = function () {
            finishSpeaking();
          };
          utter.onerror = function (err) {
            if (!didStartSpoken && err && err.error === "not-allowed") {
              speechStartedOnce = false;
              isSpeakingActive = false;
              return;
            }
            finishSpeaking();
          };

          window.speechSynthesis.speak(utter);

          let polls = 0;
          const pollIv = setInterval(function () {
            polls++;
            try {
              if (window.speechSynthesis.speaking || window.speechSynthesis.pending) {
                isSpeakingActive = true;
                didStartSpoken = true;
              } else if (polls > 3) {
                clearInterval(pollIv);
                finishSpeaking();
              } else if (polls > 90) {
                clearInterval(pollIv);
                finishSpeaking();
              }
            } catch (err) {
              clearInterval(pollIv);
              finishSpeaking();
            }
          }, 140);
        } catch (e) {
          finishSpeaking();
        }
      }

      function playWelcomeGreeting(forceSpeak, onComplete) {
        playBellChime();
        speakWelcome(Boolean(forceSpeak), onComplete);
      }

      function isSpeaking() {
        try {
          if (window.speechSynthesis && (window.speechSynthesis.speaking || window.speechSynthesis.pending)) {
            return true;
          }
        } catch (e) {}
        return isSpeakingActive;
      }

      function stopSpeech() {
        try {
          if (window.speechSynthesis) window.speechSynthesis.cancel();
        } catch (e) {}
        isSpeakingActive = false;
        onSpeechCompleteCallback = null;
      }

      function setEnabled(val) {
        enabled = Boolean(val);
        if (!enabled) stopSpeech();
      }

      function isEnabled() {
        return enabled;
      }

      return {
        playTap: playTap,
        playBellChime: playBellChime,
        speakWelcome: speakWelcome,
        playWelcomeGreeting: playWelcomeGreeting,
        isSpeaking: isSpeaking,
        stopSpeech: stopSpeech,
        setEnabled: setEnabled,
        isEnabled: isEnabled
      };
    })();

    /* Password Hashing Helper */
    function hashPassword(pwd) {
      const str = "RB_STRICT_LOCK_SALT::" + String(pwd || "");
      let h1 = 0x811c9dc5;
      let h2 = 0x01000193;
      for (let i = 0; i < str.length; i++) {
        const ch = str.charCodeAt(i);
        h1 ^= ch;
        h1 = Math.imul(h1, 0x01000193);
        h2 = (Math.imul(h2, 31) + ch) >>> 0;
      }
      return (h1 >>> 0).toString(16).padStart(8, "0") + "-" + h2.toString(16).padStart(8, "0");
    }

    /* Card Photo Generator for All 530 Items (No External URLs, No Base64) */
    function getItemPhotoDataURI(item) {
      const cat = item && item.category ? String(item.category) : "राशन";
      const name = item && item.name ? String(item.name) : "Item";
      let emoji = "🌾";
      let bg1 = "#0f766e";
      let bg2 = "#064e3b";
      if (cat === "कॉस्मेटिक") {
        emoji = "🧴";
        bg1 = "#be185d";
        bg2 = "#500724";
      } else if (cat === "कपड़ा") {
        emoji = "👕";
        bg1 = "#1d4ed8";
        bg2 = "#172554";
      }
      const shortLabel = name.replace(/[^\u0900-\u097Fa-zA-Z0-9\s]/g, "").trim().slice(0, 18) || cat;
      const safeEmoji = escapeHTML(emoji);
      const safeLabel = escapeHTML(shortLabel);
      const safeCat = escapeHTML(cat);
      const svg = `<svg xmlns="http://www.w3.org/2000/svg" width="320" height="200" viewBox="0 0 320 200"><defs><linearGradient id="g" x1="0" y1="0" x2="1" y2="1"><stop offset="0%" stop-color="${bg1}"/><stop offset="100%" stop-color="${bg2}"/></linearGradient></defs><rect width="320" height="200" rx="16" fill="url(#g)"/><rect x="10" y="10" width="300" height="180" rx="12" fill="none" stroke="#f5c542" stroke-opacity="0.55" stroke-width="2"/><text x="160" y="84" font-size="52" text-anchor="middle" dominant-baseline="middle">${safeEmoji}</text><text x="160" y="138" font-size="16" font-weight="800" fill="#fef08a" text-anchor="middle" font-family="sans-serif">${safeLabel}</text><text x="160" y="164" font-size="12" font-weight="700" fill="#d1fae5" text-anchor="middle" font-family="sans-serif">${safeCat} • फोटो कैटलॉग</text></svg>`;
      return "data:image/svg+xml;charset=utf-8," + encodeURIComponent(svg);
    }

    /* Exact 530 Shop Items Generator */
    function buildExact530ShopItems() {
      const base70 = [
        { id: "shp-1", name: "आटा (चक्की फ्रेश) 5 kg", category: "राशन", mrp: 225, rate: 195 },
        { id: "shp-2", name: "आटा (चक्की फ्रेश) 10 kg", category: "राशन", mrp: 440, rate: 385 },
        { id: "shp-3", name: "बासमती चावल 1 kg", category: "राशन", mrp: 130, rate: 105 },
        { id: "shp-4", name: "सादा चावल (रोज़ाना) 5 kg", category: "राशन", mrp: 260, rate: 220 },
        { id: "shp-5", name: "अरहर (तूर) दाल 1 kg", category: "राशन", mrp: 175, rate: 152 },
        { id: "shp-6", name: "मूंग दाल (धुली) 1 kg", category: "राशन", mrp: 145, rate: 124 },
        { id: "shp-7", name: "चना दाल 1 kg", category: "राशन", mrp: 105, rate: 88 },
        { id: "shp-8", name: "मसूर दाल 1 kg", category: "राशन", mrp: 115, rate: 96 },
        { id: "shp-9", name: "सरसों का तेल 1 L", category: "राशन", mrp: 165, rate: 142 },
        { id: "shp-10", name: "रिफ़ाइंड सोयाबीन तेल 1 L", category: "राशन", mrp: 145, rate: 125 },
        { id: "shp-11", name: "देसी घी 500 ml", category: "राशन", mrp: 340, rate: 305 },
        { id: "shp-12", name: "चीनी (शुगर) 1 kg", category: "राशन", mrp: 52, rate: 45 },
        { id: "shp-13", name: "गुड़ (देसी) 1 kg", category: "राशन", mrp: 65, rate: 54 },
        { id: "shp-14", name: "चाय पत्ती 250 g", category: "राशन", mrp: 135, rate: 115 },
        { id: "shp-15", name: "आयोडीन नमक 1 kg", category: "राशन", mrp: 28, rate: 24 },
        { id: "shp-16", name: "हल्दी पाउडर 200 g", category: "राशन", mrp: 68, rate: 55 },
        { id: "shp-17", name: "धनिया पाउडर 200 g", category: "राशन", mrp: 62, rate: 50 },
        { id: "shp-18", name: "लाल मिर्च पाउडर 200 g", category: "राशन", mrp: 78, rate: 64 },
        { id: "shp-19", name: "गरम मसाला 100 g", category: "राशन", mrp: 85, rate: 70 },
        { id: "shp-20", name: "जीरा साबुत 100 g", category: "राशन", mrp: 65, rate: 52 },
        { id: "shp-21", name: "बेसन (चने का) 1 kg", category: "राशन", mrp: 110, rate: 92 },
        { id: "shp-22", name: "सूजी (रवा) 500 g", category: "राशन", mrp: 35, rate: 28 },
        { id: "shp-23", name: "मैदा 500 g", category: "राशन", mrp: 32, rate: 26 },
        { id: "shp-24", name: "पोहा (चूड़ा) 500 g", category: "राशन", mrp: 42, rate: 34 },
        { id: "shp-25", name: "काजू साबुत 250 g", category: "राशन", mrp: 260, rate: 225 },
        { id: "shp-26", name: "बादाम गिरी 250 g", category: "राशन", mrp: 245, rate: 210 },
        { id: "shp-27", name: "किशमिश 250 g", category: "राशन", mrp: 110, rate: 90 },
        { id: "shp-28", name: "अमचूर पाउडर 100 g", category: "राशन", mrp: 48, rate: 38 },
        { id: "shp-29", name: "काली मिर्च 50 g", category: "राशन", mrp: 58, rate: 48 },
        { id: "shp-30", name: "इलायची हरी 25 g", category: "राशन", mrp: 95, rate: 80 },
        { id: "shp-31", name: "फ़ेस क्रीम / मॉइस्चराइज़र 100 ml", category: "कॉस्मेटिक", mrp: 185, rate: 155 },
        { id: "shp-32", name: "फ़ेस वॉश (नीम / एलोवेरा) 100 ml", category: "कॉस्मेटिक", mrp: 140, rate: 115 },
        { id: "shp-33", name: "नहाने का साबुन (पैक ऑफ़ 4)", category: "कॉस्मेटिक", mrp: 160, rate: 138 },
        { id: "shp-34", name: "शैम्पू (हर्बल / एंटी डैंड्रफ) 180 ml", category: "कॉस्मेटिक", mrp: 165, rate: 135 },
        { id: "shp-35", name: "हेयर ऑयल (नारियल / आंवला) 200 ml", category: "कॉस्मेटिक", mrp: 115, rate: 95 },
        { id: "shp-36", name: "टूथपेस्ट (फ़ैमिली पैक) 200 g", category: "कॉस्मेटिक", mrp: 118, rate: 98 },
        { id: "shp-37", name: "टूथब्रश (सॉफ़्ट पैक ऑफ़ 2)", category: "कॉस्मेटिक", mrp: 65, rate: 50 },
        { id: "shp-38", name: "टैल्कम पाउडर 200 g", category: "कॉस्मेटिक", mrp: 130, rate: 108 },
        { id: "shp-39", name: "बॉडी लोशन 200 ml", category: "कॉस्मेटिक", mrp: 210, rate: 175 },
        { id: "shp-40", name: "परफ़्यूम / डियो स्प्रे 150 ml", category: "कॉस्मेटिक", mrp: 225, rate: 185 },
        { id: "shp-41", name: "लिप बाम / लिपस्टिक", category: "कॉस्मेटिक", mrp: 150, rate: 120 },
        { id: "shp-42", name: "काजल पेंसिल (वाटरप्रूफ़)", category: "कॉस्मेटिक", mrp: 160, rate: 130 },
        { id: "shp-43", name: "नेल पॉलिश सेट (3 पीस)", category: "कॉस्मेटिक", mrp: 180, rate: 145 },
        { id: "shp-44", name: "फ़ेस पाउडर / कॉम्पैक्ट", category: "कॉस्मेटिक", mrp: 195, rate: 160 },
        { id: "shp-45", name: "शेविंग क्रीम व रेज़र किट", category: "कॉस्मेटिक", mrp: 145, rate: 120 },
        { id: "shp-46", name: "हैंड वॉश रिफ़िल 750 ml", category: "कॉस्मेटिक", mrp: 125, rate: 102 },
        { id: "shp-47", name: "डिटर्जेंट पाउडर 1 kg", category: "कॉस्मेटिक", mrp: 135, rate: 112 },
        { id: "shp-48", name: "कपड़े धोने का साबुन (4 पीस)", category: "कॉस्मेटिक", mrp: 96, rate: 82 },
        { id: "shp-49", name: "बर्तन धोने का लिक्विड 500 ml", category: "कॉस्मेटिक", mrp: 110, rate: 90 },
        { id: "shp-50", name: "सनस्क्रीन लोशन SPF 50 (100 ml)", category: "कॉस्मेटिक", mrp: 260, rate: 215 },
        { id: "shp-51", name: "साड़ी (कॉटन / सिल्क प्रिंटेड)", category: "कपड़ा", mrp: 799, rate: 580 },
        { id: "shp-52", name: "जेंट्स फ़ॉर्मल शर्ट (कॉटन)", category: "कपड़ा", mrp: 699, rate: 490 },
        { id: "shp-53", name: "जेंट्स ट्राउज़र / पैंट", category: "कपड़ा", mrp: 899, rate: 650 },
        { id: "shp-54", name: "लेडीज़ सलवार सूट पीस (अनस्टिच्ड)", category: "कपड़ा", mrp: 850, rate: 620 },
        { id: "shp-55", name: "कुर्ता पायजामा सेट (जेंट्स)", category: "कपड़ा", mrp: 950, rate: 720 },
        { id: "shp-56", name: "जींस पैंट (डेनिम स्ट्रेचेबल)", category: "कपड़ा", mrp: 1199, rate: 850 },
        { id: "shp-57", name: "टी-शर्ट (राउंड नेक कॉटन)", category: "कपड़ा", mrp: 399, rate: 260 },
        { id: "shp-58", name: "बच्चों का ड्रेस सेट (किड्स वियर)", category: "कपड़ा", mrp: 549, rate: 390 },
        { id: "shp-59", name: "दुपट्टा / चुन्नी (शिफ़ॉन व कॉटन)", category: "कपड़ा", mrp: 249, rate: 175 },
        { id: "shp-60", name: "बेडशीट डबल बेड (2 तकिया कवर सहित)", category: "कपड़ा", mrp: 699, rate: 480 },
        { id: "shp-61", name: "बाथ टॉवल (सूती बड़ा तौलिया)", category: "कपड़ा", mrp: 299, rate: 210 },
        { id: "shp-62", name: "रुमाल सेट (6 पीस कॉटन)", category: "कपड़ा", mrp: 150, rate: 110 },
        { id: "shp-63", name: "मोज़े / सॉक्स (3 जोड़ी पैक)", category: "कपड़ा", mrp: 180, rate: 130 },
        { id: "shp-64", name: "अंडरगार्मेंट्स कॉटन पैक (3 पीस)", category: "कपड़ा", mrp: 360, rate: 275 },
        { id: "shp-65", name: "शॉल / ऊनी चादर (सर्दियों के लिए)", category: "कपड़ा", mrp: 650, rate: 470 },
        { id: "shp-66", name: "ब्लाउज़ पीस (मैचिंग कॉटन/सिल्क)", category: "कपड़ा", mrp: 140, rate: 95 },
        { id: "shp-67", name: "पेटीकोट (कॉटन साया)", category: "कपड़ा", mrp: 220, rate: 165 },
        { id: "shp-68", name: "लुंगी / गमछा (देसी सूती)", category: "कपड़ा", mrp: 190, rate: 140 },
        { id: "shp-69", name: "लेडीज़ कुर्ती (डेली वियर)", category: "कपड़ा", mrp: 599, rate: 420 },
        { id: "shp-70", name: "कंबल / ब्लैंकेट (सॉफ़्ट फ़्लीज़)", category: "कपड़ा", mrp: 999, rate: 740 }
      ];

      const packLabels = ["इकोनॉमी पैक", "फ़ैमिली कॉम्बो", "प्रीमियम ब्रांड", "सुपर सेवर पैक", "मिनी पैक", "होलसेल पैक", "स्पेशल क्वालिटी"];
      const mults = [0.9, 1.45, 1.25, 1.05, 0.65, 1.6, 1.15];
      const list = base70.slice();

      for (let i = 71; i <= 530; i++) {
        const idx0 = (i - 71) % 70;
        const packIdx = Math.floor((i - 71) / 70) % packLabels.length;
        const base = base70[idx0];
        const m = mults[packIdx];
        const mrp = Math.max(15, Math.round((base.mrp * m) / 5) * 5);
        const rate = Math.max(15, Math.round((base.rate * m) / 5) * 5);
        list.push({
          id: "shp-" + i,
          name: base.name + " (" + packLabels[packIdx] + ") #" + i,
          category: base.category,
          mrp: mrp,
          rate: rate
        });
      }
      return list;
    }

    const INITIAL_DATA = {
      lang: "hi",
      activeModule: 1,
      activeDeductionAccount: "PF",
      accounts: [],
      session: {
        isAuthenticated: false,
        userId: "",
        mobile: "",
        name: "Raja Babu",
        playerTag: "Player904730",
        uid: "36904730",
        photo: ""
      },
      expenses: [
        { id: "exp-1797014894543", date: "2026-12-11", spender: "Raja Babu", paidToOrPlace: "Suman Kumari", itemsPurpose: "Beg", amount: 150 },
        { id: "exp-1797014792676", date: "2026-12-11", spender: "Raja babu", paidToOrPlace: "Suman Kumari", itemsPurpose: "Mobile recharge", amount: 301 },
        { id: "exp-1797014740309", date: "2026-12-11", spender: "Raja babu", paidToOrPlace: "Suman Kumari", itemsPurpose: "Dezy kumari Loan", amount: 1800 },
        { id: "exp-1797014662498", date: "2026-12-11", spender: "Raja Babu", paidToOrPlace: "Suman Kumari", itemsPurpose: "Loan priyanka kumari", amount: 4000 },
        { id: "exp-1796991793198", date: "2026-12-11", spender: "Raja Babu", paidToOrPlace: "Risu babu", itemsPurpose: "Shopping", amount: 1515 },
        { id: "exp-1796990093869", date: "2026-12-10", spender: "Raja babu", paidToOrPlace: "Har machali market", itemsPurpose: "Machhali", amount: 100 },
        { id: "exp-1796990028284", date: "2026-12-11", spender: "Raja babu", paidToOrPlace: "Room me Flipkart shopping", itemsPurpose: "Ration", amount: 1915 },
        { id: "exp-1796989850215", date: "2026-12-10", spender: "Raja Babu", paidToOrPlace: "Dukaan", itemsPurpose: "Diba", amount: 140 }
      ],
      shopItems: buildExact530ShopItems(),
      cart: [],
      loans: [
        {
          id: "ln-1796990805578",
          name: "Suresh patrakaar",
          mobile: "00000",
          address: "Bihar",
          principal: 20000,
          interestAdded: 0,
          jamaPaid: 0,
          interestPaid: 0,
          loanType: "सामाजिक",
          interestRate: 5,
          note: "",
          history: [{ date: "2026-12-11", type: "मूल राशि दर्ज", amount: 20000 }]
        },
        {
          id: "ln-1796990710726",
          name: "Raju Kumar",
          mobile: "0000000",
          address: "Bikram pur bande",
          principal: 20000,
          interestAdded: 0,
          jamaPaid: 0,
          interestPaid: 0,
          loanType: "सामाजिक",
          interestRate: 5,
          note: "",
          history: [{ date: "2026-12-11", type: "मूल राशि दर्ज", amount: 20000 }]
        },
        {
          id: "ln-1796990630831",
          name: "Nibha kumari",
          mobile: "000000000",
          address: "Bardhaman West Bengal lakshmipur math",
          principal: 10000,
          interestAdded: 0,
          jamaPaid: 0,
          interestPaid: 0,
          loanType: "फ़ैमिली",
          interestRate: 3,
          note: "",
          history: [{ date: "2026-12-11", type: "मूल राशि दर्ज", amount: 10000 }]
        },
        {
          id: "ln-1796990561199",
          name: "Amit Kumar",
          mobile: "000000000",
          address: "Bikram pur bande",
          principal: 500,
          interestAdded: 0,
          jamaPaid: 0,
          interestPaid: 0,
          loanType: "फ़ैमिली",
          interestRate: 0,
          note: "",
          history: [{ date: "2026-12-11", type: "मूल राशि दर्ज", amount: 500 }]
        }
      ],
      insurances: [],
      incomes: [
        {
          id: "inc-1796991491389",
          accountType: "PF",
          date: "2026-12-10",
          personName: "Raja babu",
          address: "Bikram pur bande",
          companyName: "HIREZY INNOVATIONS PRIVATE LIMITED",
          salary: 11652,
          bankAccount: "0000",
          pfNumber: "00000",
          pfAmount: 0
        }
      ]
    };

    const STORAGE_KEY = "RAJA_BABU_SMART_KHATA_V8";
    let appState = JSON.parse(JSON.stringify(INITIAL_DATA));
    let currentRationCategory = "ALL";
    let cameraTargetMode = "search";
    let cameraTargetItemId = null;
    let activeMediaStream = null;
    let splashDismissed = false;
    let lastPreviewHTML = "";
    let lastPreviewFilename = "Raja-Babu-Report.html";

    let pendingRegOTP = "";
    let pendingRegMobile = "";

    let isFormatUnlocked = false;
    let pendingFormatOTP = "";
    let pendingFormatMobile = "";
    let pendingFormatName = "";

    function safeLoadState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (!raw) return JSON.parse(JSON.stringify(INITIAL_DATA));
        const parsed = JSON.parse(raw);
        if (!parsed || typeof parsed !== "object") return JSON.parse(JSON.stringify(INITIAL_DATA));
        return {
          ...JSON.parse(JSON.stringify(INITIAL_DATA)),
          ...parsed,
          activeDeductionAccount: parsed.activeDeductionAccount === "GOVERNMENT" ? "GOVERNMENT" : "PF",
          accounts: Array.isArray(parsed.accounts) ? parsed.accounts : [],
          session: {
            ...JSON.parse(JSON.stringify(INITIAL_DATA.session)),
            ...(parsed.session || {})
          },
          expenses: Array.isArray(parsed.expenses) && parsed.expenses.length > 0 ? parsed.expenses : INITIAL_DATA.expenses.slice(),
          loans: Array.isArray(parsed.loans) && parsed.loans.length > 0 ? parsed.loans : INITIAL_DATA.loans.slice(),
          insurances: Array.isArray(parsed.insurances) ? parsed.insurances : [],
          incomes: Array.isArray(parsed.incomes) && parsed.incomes.length > 0
            ? parsed.incomes.map(function (inc) {
                return { ...inc, accountType: inc.accountType === "GOVERNMENT" ? "GOVERNMENT" : "PF" };
              })
            : INITIAL_DATA.incomes.slice(),
          shopItems: Array.isArray(parsed.shopItems) && parsed.shopItems.length > 0 ? parsed.shopItems : buildExact530ShopItems(),
          cart: Array.isArray(parsed.cart) ? parsed.cart : []
        };
      } catch (e) {
        return JSON.parse(JSON.stringify(INITIAL_DATA));
      }
    }

    function saveState() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(appState));
      } catch (e) {}
    }

    /* Splash Screen Controller */
    let splashTimerInterval = null;
    let splashSafetyTimeout = null;
    let splashSecondsElapsed = 0;
    let speechFinishedFlag = false;
    const MIN_SPLASH_SECONDS = 2.2;
    const MAX_SPLASH_SECONDS = 7.5;

    function handleSplashTap() {
      soundEngine.playWelcomeGreeting(true, function () {
        speechFinishedFlag = true;
        updateSplashStatusUI();
        checkAndAdvanceToLogin();
      });
      updateSplashStatusUI();
    }

    function forceAdvanceToLogin() {
      soundEngine.stopSpeech();
      speechFinishedFlag = true;
      dismissSplash();
    }

    function checkAndAdvanceToLogin() {
      if (splashDismissed) return;
      if (!soundEngine.isSpeaking() && speechFinishedFlag && splashSecondsElapsed >= MIN_SPLASH_SECONDS) {
        dismissSplash();
      }
    }

    function updateSplashStatusUI() {
      const secText = splashSecondsElapsed.toFixed(1) + "s";
      const liveEl = document.getElementById("splash-live-seconds");
      const pctEl = document.getElementById("splash-percent");
      const barEl = document.getElementById("splash-bar");
      const statusEl = document.getElementById("splash-speech-text");

      if (liveEl) liveEl.textContent = secText;
      if (pctEl) pctEl.textContent = secText;
      if (barEl) {
        const progress = Math.min(100, Math.round((splashSecondsElapsed / MIN_SPLASH_SECONDS) * 100));
        barEl.style.width = progress + "%";
      }
      if (statusEl) {
        if (soundEngine.isSpeaking()) {
          statusEl.textContent = "\"स्वागत है राजा बाबू डिजिटल खाता में\" बोला जा रहा है... (" + secText + ")";
        } else if (splashSecondsElapsed < MIN_SPLASH_SECONDS) {
          statusEl.textContent = "सेकंड टाइमर चल रहा है... (" + secText + " / " + MIN_SPLASH_SECONDS.toFixed(1) + "s)";
        } else {
          statusEl.textContent = "पूरा हुआ! Login स्क्रीन खुल रही है...";
        }
      }
    }

    function dismissSplash() {
      if (splashDismissed) return;
      splashDismissed = true;
      try {
        if (splashTimerInterval) {
          clearInterval(splashTimerInterval);
          splashTimerInterval = null;
        }
        if (splashSafetyTimeout) {
          clearTimeout(splashSafetyTimeout);
          splashSafetyTimeout = null;
        }
        const splash = document.getElementById("splash-screen");
        if (splash) {
          splash.classList.add("opacity-0");
          setTimeout(function () {
            splash.classList.add("hidden");
            enforceAuthGate();
          }, 150);
        } else {
          enforceAuthGate();
        }
      } catch (e) {
        enforceAuthGate();
      }
    }

    function startQuickSplash() {
      splashSecondsElapsed = 0;
      speechFinishedFlag = false;
      updateSplashStatusUI();

      soundEngine.playWelcomeGreeting(false, function () {
        speechFinishedFlag = true;
        updateSplashStatusUI();
        checkAndAdvanceToLogin();
      });

      splashTimerInterval = setInterval(function () {
        splashSecondsElapsed += 0.1;
        updateSplashStatusUI();
        if (!soundEngine.isSpeaking() && splashSecondsElapsed >= MIN_SPLASH_SECONDS) {
          speechFinishedFlag = true;
        }
        checkAndAdvanceToLogin();
      }, 100);

      splashSafetyTimeout = setTimeout(function () {
        soundEngine.stopSpeech();
        speechFinishedFlag = true;
        dismissSplash();
      }, MAX_SPLASH_SECONDS * 1000);
    }

    /* Authentication & Format Recovery */
    function enforceAuthGate() {
      const authScreen = document.getElementById("auth-screen");
      const mainApp = document.getElementById("main-app");
      if (!authScreen || !mainApp) return;

      const validUser = Boolean(
        appState.session &&
        appState.session.isAuthenticated &&
        Array.isArray(appState.accounts) &&
        appState.accounts.some(function (a) {
          return Boolean(a.passwordHash) && (
            (appState.session.mobile && a.mobile === appState.session.mobile) ||
            (appState.session.userId && a.userId === appState.session.userId)
          );
        })
      );

      if (validUser) {
        authScreen.classList.add("hidden");
        mainApp.classList.remove("hidden");
      } else {
        appState.session.isAuthenticated = false;
        mainApp.classList.add("hidden");
        authScreen.classList.remove("hidden");
        switchAuthMode(appState.accounts.length > 0 ? "login" : "register");
      }
    }

    function openAuthScreen(mode) {
      switchAuthMode(mode || "login");
      const mainApp = document.getElementById("main-app");
      const authScreen = document.getElementById("auth-screen");
      if (mainApp) mainApp.classList.add("hidden");
      if (authScreen) authScreen.classList.remove("hidden");
    }

    function switchAuthMode(mode) {
      const loginCard = document.getElementById("login-card");
      const regCard = document.getElementById("register-card");
      const fmtCard = document.getElementById("format-card");

      if (loginCard) loginCard.classList.toggle("hidden", mode !== "login");
      if (regCard) regCard.classList.toggle("hidden", mode !== "register");
      if (fmtCard) fmtCard.classList.toggle("hidden", mode !== "format");

      if (mode === "format") {
        updateFormatUIState();
      }
    }

    function generateRegOTP() {
      const mob = (document.getElementById("reg-mobile").value || "").trim();
      if (!/^\d{10}$/.test(mob)) {
        showToast("⚠️ कृपया पहले सही 10 अंकों का Mobile Number दर्ज करें!");
        return;
      }
      const code = String(Math.floor(100000 + Math.random() * 900000));
      pendingRegOTP = code;
      pendingRegMobile = mob;
      document.getElementById("reg-otp").value = code;
      document.getElementById("reg-otp-hint").textContent = "✅ OTP भेजा गया: " + code + " (+91 " + mob + ")";
      showToast("📩 OTP: " + code);
    }

    function handleRegister() {
      const name = (document.getElementById("reg-name").value || "").trim();
      const mob = (document.getElementById("reg-mobile").value || "").trim();
      const otp = (document.getElementById("reg-otp").value || "").trim();
      const pwd = document.getElementById("reg-password").value || "";
      const cpwd = document.getElementById("reg-confirm-password").value || "";

      if (!name) {
        showToast("⚠️ कृपया अपना पूरा नाम दर्ज करें!");
        return;
      }
      if (!/^\d{10}$/.test(mob)) {
        showToast("⚠️ कृपया सही 10 अंकों का Mobile Number दर्ज करें!");
        return;
      }
      if (!otp || !pendingRegOTP || otp !== pendingRegOTP || mob !== pendingRegMobile) {
        showToast("⚠️ कृपया Send OTP दबाएं और सही OTP सत्यापित करें!");
        return;
      }
      if (!pwd || pwd.length < 4) {
        showToast("🔒 कृपया कम से कम 4 अक्षरों का अपना Password बनाएं!");
        return;
      }
      if (pwd !== cpwd) {
        showToast("❌ Password और Confirm Password मेल नहीं खाते!");
        return;
      }

      const existingIdx = appState.accounts.findIndex(function (a) { return a.mobile === mob; });
      const generatedUserId = existingIdx !== -1 && appState.accounts[existingIdx].userId
        ? appState.accounts[existingIdx].userId
        : ("RB-" + mob.slice(-4) + "-" + String(Math.floor(100 + Math.random() * 900)));

      const newAcc = {
        userId: generatedUserId,
        mobile: mob,
        name: name,
        playerTag: name,
        uid: generatedUserId.replace(/\D/g, "") || "36904730",
        passwordHash: hashPassword(pwd),
        photo: existingIdx !== -1 ? appState.accounts[existingIdx].photo : ""
      };

      if (existingIdx !== -1) appState.accounts[existingIdx] = newAcc;
      else appState.accounts.push(newAcc);

      pendingRegOTP = "";
      pendingRegMobile = "";
      document.getElementById("reg-name").value = "";
      document.getElementById("reg-mobile").value = "";
      document.getElementById("reg-otp").value = "";
      document.getElementById("reg-password").value = "";
      document.getElementById("reg-confirm-password").value = "";
      document.getElementById("reg-otp-hint").textContent = "रजिस्टर करने के लिए Send OTP दबाएं।";

      appState.session.isAuthenticated = false;
      saveState();

      const banner = document.getElementById("auth-success-banner");
      const title = document.getElementById("auth-banner-title");
      const details = document.getElementById("auth-success-details");
      if (banner && title && details) {
        title.textContent = "✅ Registration Successfully! (रजिस्ट्रेशन सफल)";
        details.innerHTML = `आपका User ID बन गया है: <b class="text-amber-300">${escapeHTML(generatedUserId)}</b> (Name: <b>${escapeHTML(name)}</b>, Mobile: <b>${escapeHTML(mob)}</b>)। अब केवल इसी User ID/Mobile और अपने बनाए Password से Login होगा।`;
        banner.classList.remove("hidden");
      }

      document.getElementById("login-userid").value = "";
      document.getElementById("login-password").value = "";
      switchAuthMode("login");
      showToast("✅ Registration Successfully! User ID: " + generatedUserId);
    }

    function handleLogin() {
      const uidOrMob = (document.getElementById("login-userid").value || "").trim();
      const pwd = document.getElementById("login-password").value || "";

      if (!uidOrMob) {
        showToast("⚠️ कृपया अपना रजिस्टर्ड User ID या Mobile Number दर्ज करें!");
        return;
      }
      if (!pwd) {
        showToast("🔒 बिना Password के प्रवेश नहीं होगा! कृपया अपना पासवर्ड दर्ज करें।");
        return;
      }

      const acc = appState.accounts.find(function (a) {
        return a.mobile === uidOrMob || String(a.userId || "").toLowerCase() === uidOrMob.toLowerCase();
      });

      if (!acc) {
        showToast("❌ यह User ID / Mobile रजिस्टर्ड नहीं है! पहले New Register करें।");
        return;
      }

      if (!acc.passwordHash) {
        showToast("🔒 पासवर्ड Format लॉक है! कृपया Format + Mobile + Name + OTP से नया Password बनाएं।");
        return;
      }

      if (acc.passwordHash !== hashPassword(pwd)) {
        showToast("❌ गलत Password! केवल रजिस्टर्ड Password से ही Login होगा।");
        return;
      }

      document.getElementById("login-userid").value = "";
      document.getElementById("login-password").value = "";

      appState.session = {
        isAuthenticated: true,
        userId: acc.userId,
        mobile: acc.mobile,
        name: acc.name,
        playerTag: acc.playerTag || acc.name,
        uid: acc.uid || "36904730",
        photo: acc.photo || ""
      };
      saveState();
      enforceAuthGate();
      renderAll();
      showToast("✅ लॉगिन सफल! स्वागत है " + acc.name);
    }

    function updateFormatUIState() {
      const badge = document.getElementById("format-status-badge");
      if (!badge) return;
      if (isFormatUnlocked) {
        badge.textContent = "✅ Format हो गया! अब Mobile + Name + OTP सत्यापित करें";
        badge.className = "text-xs font-extrabold text-lime-300";
      } else {
        badge.textContent = "चरण 1: पहले 'Format करें' बटन दबाएं";
        badge.className = "text-xs font-extrabold text-amber-300";
      }
    }

    function executeFormatPasswordLock() {
      isFormatUnlocked = true;
      pendingFormatOTP = "";
      pendingFormatMobile = "";
      pendingFormatName = "";
      appState.accounts.forEach(function (a) {
        a.passwordHash = "";
      });
      appState.session.isAuthenticated = false;
      saveState();
      updateFormatUIState();
      document.getElementById("fmt-otp-hint").textContent = "✅ Format पूरा! अब अपना Mobile Number + पूरा नाम डालकर OTP भेजें।";
      showToast("🧨 Format हो गया! अब Mobile + नाम + OTP से नया Password बनाएं।");
    }

    function generateFormatOTP() {
      if (!isFormatUnlocked) {
        showToast("⚠️ बिना Format के Password बदला नहीं जाएगा! पहले 'Format करें' दबाएं।");
        return;
      }
      const mob = (document.getElementById("fmt-mobile").value || "").trim();
      const name = (document.getElementById("fmt-name").value || "").trim();

      if (!/^\d{10}$/.test(mob)) {
        showToast("⚠️ कृपया सही 10 अंकों का रजिस्टर्ड Mobile Number दर्ज करें!");
        return;
      }
      if (!name) {
        showToast("⚠️ कृपया अपना रजिस्टर्ड पूरा नाम दर्ज करें!");
        return;
      }

      const acc = appState.accounts.find(function (a) {
        return a.mobile === mob && String(a.name || "").trim().toLowerCase() === name.toLowerCase();
      });

      if (!acc) {
        showToast("❌ यह Mobile Number और नाम रजिस्टर्ड रिकॉर्ड से मेल नहीं खाता!");
        return;
      }

      const code = String(Math.floor(100000 + Math.random() * 900000));
      pendingFormatOTP = code;
      pendingFormatMobile = mob;
      pendingFormatName = name;
      document.getElementById("fmt-otp").value = code;
      document.getElementById("fmt-otp-hint").textContent = "✅ सत्यापन OTP: " + code + " (+91 " + mob + ")";
      showToast("📩 Format Recovery OTP: " + code);
    }

    function handleFormatPasswordReset() {
      if (!isFormatUnlocked) {
        showToast("⚠️ बिना Format के Password नहीं बदलेगा! पहले 'Format करें' दबाएं।");
        return;
      }

      const mob = (document.getElementById("fmt-mobile").value || "").trim();
      const name = (document.getElementById("fmt-name").value || "").trim();
      const otp = (document.getElementById("fmt-otp").value || "").trim();
      const npwd = document.getElementById("fmt-new-password").value || "";
      const cpwd = document.getElementById("fmt-confirm-password").value || "";

      if (!/^\d{10}$/.test(mob) || !name) {
        showToast("⚠️ कृपया Mobile Number और पूरा नाम दर्ज करें!");
        return;
      }

      const accIdx = appState.accounts.findIndex(function (a) {
        return a.mobile === mob && String(a.name || "").trim().toLowerCase() === name.toLowerCase();
      });

      if (accIdx === -1) {
        showToast("❌ Mobile Number या नाम गलत है! खाता सत्यापित नहीं हो सका।");
        return;
      }

      if (
        !otp ||
        !pendingFormatOTP ||
        otp !== pendingFormatOTP ||
        mob !== pendingFormatMobile ||
        name.toLowerCase() !== pendingFormatName.toLowerCase()
      ) {
        showToast("⚠️ कृपया सही OTP सत्यापित करें!");
        return;
      }

      if (!npwd || npwd.length < 4) {
        showToast("🔒 कृपया कम से कम 4 अक्षरों का नया Password बनाएं!");
        return;
      }
      if (npwd !== cpwd) {
        showToast("❌ नया Password और Confirm Password मेल नहीं खाते!");
        return;
      }

      appState.accounts[accIdx].passwordHash = hashPassword(npwd);
      const userId = appState.accounts[accIdx].userId;

      isFormatUnlocked = false;
      pendingFormatOTP = "";
      pendingFormatMobile = "";
      pendingFormatName = "";
      document.getElementById("fmt-mobile").value = "";
      document.getElementById("fmt-name").value = "";
      document.getElementById("fmt-otp").value = "";
      document.getElementById("fmt-new-password").value = "";
      document.getElementById("fmt-confirm-password").value = "";
      document.getElementById("fmt-otp-hint").textContent = "पहले Format करें, फिर Mobile + Name डालकर OTP भेजें।";

      appState.session.isAuthenticated = false;
      saveState();

      const banner = document.getElementById("auth-success-banner");
      const title = document.getElementById("auth-banner-title");
      const details = document.getElementById("auth-success-details");
      if (banner && title && details) {
        title.textContent = "✅ Password Reset Successfully!";
        details.innerHTML = `खाता <b>${escapeHTML(name)}</b> (User ID: <b class="text-amber-300">${escapeHTML(userId)}</b>) का नया Password सेव हो गया है। अब इसी User ID/Mobile और नए Password से Login करें।`;
        banner.classList.remove("hidden");
      }

      document.getElementById("login-userid").value = "";
      document.getElementById("login-password").value = "";
      switchAuthMode("login");
      showToast("✅ नया Password बन गया! अब Login करें।");
    }

    function logoutUser() {
      appState.session.isAuthenticated = false;
      saveState();
      closeProfileModal();
      enforceAuthGate();
      showToast("🚪 Logout हो गया। Login करने के लिए User ID व Password डालें।");
    }

    /* Financial Calculations (Separate PF & Government Accounts + Permanent Active Deduction Account) */
    function getActiveDeductionAccount() {
      return appState.activeDeductionAccount === "GOVERNMENT" ? "GOVERNMENT" : "PF";
    }

    function getAccountLabel(accType) {
      return accType === "GOVERNMENT" ? "Government खाता" : "PF खाता";
    }

    function setPermanentDeductionAccount(accType) {
      const normalized = accType === "GOVERNMENT" ? "GOVERNMENT" : "PF";
      appState.activeDeductionAccount = normalized;
      saveState();
      renderAll();
      showToast("📌 स्थायी कटौती खाता सेट: " + getAccountLabel(normalized));
    }

    function calculateFinancials() {
      const activeAcc = getActiveDeductionAccount();
      const pfPool = appState.incomes
        .filter(function (item) { return (item.accountType || "PF") !== "GOVERNMENT"; })
        .reduce(function (sum, item) {
          return sum + (Number(item.salary) || 0) + (Number(item.pfAmount) || 0);
        }, 0);

      const govPool = appState.incomes
        .filter(function (item) { return item.accountType === "GOVERNMENT"; })
        .reduce(function (sum, item) {
          return sum + (Number(item.salary) || 0) + (Number(item.pfAmount) || 0);
        }, 0);

      const totalIncomePool = pfPool + govPool;
      const totalExpenses = appState.expenses.reduce(function (sum, item) {
        return sum + (Number(item.amount) || 0);
      }, 0);
      const totalLoanPrincipal = appState.loans.reduce(function (sum, ln) {
        return sum + (Number(ln.principal) || 0);
      }, 0);
      const totalInsuranceAmount = (appState.insurances || []).reduce(function (sum, pol) {
        return sum + (Number(pol.baseAmount) || 0) + (Number(pol.interestAmount) || 0);
      }, 0);

      const pfRemaining = activeAcc === "PF" ? pfPool - totalExpenses : pfPool;
      const govRemaining = activeAcc === "GOVERNMENT" ? govPool - totalExpenses : govPool;
      const activeRemainingBaki = activeAcc === "GOVERNMENT" ? govRemaining : pfRemaining;
      const totalRemainingBaki = pfRemaining + govRemaining;

      return {
        activeDeductionAccount: activeAcc,
        pfPool: pfPool,
        govPool: govPool,
        pfRemaining: pfRemaining,
        govRemaining: govRemaining,
        activeRemainingBaki: activeRemainingBaki,
        totalIncomePool: totalIncomePool,
        totalExpenses: totalExpenses,
        totalLoanPrincipal: totalLoanPrincipal,
        totalInsuranceAmount: totalInsuranceAmount,
        remainingBaki: totalRemainingBaki
      };
    }

    function switchTab(tabName) {
      const tabs = ["home", "income", "expenses", "loans", "insurance", "ration", "backup"];
      tabs.forEach(function (t) {
        const el = document.getElementById("tab-" + t);
        if (el) el.classList.toggle("hidden", t !== tabName);
      });
      renderAll();
      try {
        window.scrollTo({ top: 0, behavior: "smooth" });
      } catch (e) {}
    }

    function toggleSound() {
      soundEngine.setEnabled(!soundEngine.isEnabled());
      const btn = document.getElementById("sound-toggle-btn");
      if (btn) btn.textContent = soundEngine.isEnabled() ? "🔊" : "🔇";
      showToast(soundEngine.isEnabled() ? "🔊 आवाज़ चालू" : "🔇 आवाज़ बंद");
    }

    function renderAll() {
      try {
        const fin = calculateFinancials();
        const sess = appState.session || INITIAL_DATA.session;

        const hName = document.getElementById("header-user-name");
        const hBaki = document.getElementById("header-baki-amount");
        const hDeductBadge = document.getElementById("header-active-deduct-badge");
        const hImg = document.getElementById("header-avatar-img");
        const hIcon = document.getElementById("header-avatar-icon");
        const pImg = document.getElementById("profile-modal-img");
        const pIcon = document.getElementById("profile-modal-icon");

        if (hName) hName.textContent = sess.name || "Raja Babu";
        if (hBaki) hBaki.textContent = formatINR(fin.activeRemainingBaki);
        if (hDeductBadge) hDeductBadge.textContent = getAccountLabel(fin.activeDeductionAccount);

        if (sess.photo) {
          if (hImg) { hImg.src = sess.photo; hImg.classList.remove("hidden"); }
          if (hIcon) hIcon.classList.add("hidden");
          if (pImg) { pImg.src = sess.photo; pImg.classList.remove("hidden"); }
          if (pIcon) pIcon.classList.add("hidden");
        } else {
          if (hImg) hImg.classList.add("hidden");
          if (hIcon) hIcon.classList.remove("hidden");
          if (pImg) pImg.classList.add("hidden");
          if (pIcon) pIcon.classList.remove("hidden");
        }

        const hubExpTot = document.getElementById("hub-expense-total");
        const hubExpCnt = document.getElementById("hub-expense-count");
        const hubRatTot = document.getElementById("hub-ration-total");
        const hubLoanTot = document.getElementById("hub-loan-total");
        const hubLoanCnt = document.getElementById("hub-loan-count");
        const hubInsTot = document.getElementById("hub-insurance-total");
        const hubInsCnt = document.getElementById("hub-insurance-count");
        const hubIncTot = document.getElementById("hub-income-total");
        const navLoanBadge = document.getElementById("nav-loan-badge");

        if (hubExpTot) hubExpTot.textContent = formatINR(fin.totalExpenses);
        if (hubExpCnt) hubExpCnt.textContent = appState.expenses.length + " एंट्री";
        if (hubRatTot) hubRatTot.textContent = appState.shopItems.length + " आइटम";
        if (hubLoanTot) hubLoanTot.textContent = formatINR(fin.totalLoanPrincipal);
        if (hubLoanCnt) hubLoanCnt.textContent = appState.loans.length + " खाते";
        if (hubInsTot) hubInsTot.textContent = formatINR(fin.totalInsuranceAmount);
        if (hubInsCnt) hubInsCnt.textContent = (appState.insurances || []).length + " पॉलिसी";
        if (hubIncTot) hubIncTot.textContent = formatINR(fin.totalIncomePool);
        if (navLoanBadge) navLoanBadge.textContent = String(appState.loans.length);

        renderRecentHomeExpenses();
        renderIncomeList(fin);
        renderExpensesList(fin);
        renderLoansList(fin);
        renderInsuranceList(fin);
        renderRationCatalog();
        updateCartUI();
      } catch (e) {}
    }

    /* Expenses Rendering + Paint PNG Download + Edit + Delete */
    function renderRecentHomeExpenses() {
      const box = document.getElementById("home-recent-expenses");
      if (!box) return;
      const recent = appState.expenses.slice(0, 4);
      box.innerHTML = recent.map(function (exp) {
        return `
          <div class="bg-[#04241a] border border-[#d4af37]/35 rounded-xl p-2.5 flex items-center justify-between gap-2">
            <div class="min-w-0">
              <div class="text-xs font-extrabold text-white truncate">${escapeHTML(exp.itemsPurpose)}</div>
              <div class="text-[11px] text-emerald-300 truncate">${escapeHTML(exp.date)} • ${escapeHTML(exp.paidToOrPlace)}</div>
            </div>
            <div class="flex items-center gap-1.5 shrink-0">
              <span class="text-xs font-black text-amber-300">-${formatINR(exp.amount)}</span>
              <button type="button" onclick="downloadExpensePaintPNG('${exp.id}')" class="px-2 py-1 rounded-lg bg-amber-500/20 border border-amber-400/60 text-amber-200 text-[10px] font-bold" title="Paint PNG">🎨</button>
              <button type="button" onclick="openEditExpenseModal('${exp.id}')" class="px-2 py-1 rounded-lg bg-sky-500/20 border border-sky-400/60 text-sky-200 text-[10px] font-bold" title="Edit">✏️</button>
              <button type="button" onclick="deleteExpense('${exp.id}')" class="px-2 py-1 rounded-lg bg-red-600/25 border border-red-400/60 text-red-200 text-[10px] font-bold" title="Delete">🗑️</button>
            </div>
          </div>
        `;
      }).join("");
    }

    function renderExpensesList(fin) {
      const tabTot = document.getElementById("expense-tab-total");
      if (tabTot) tabTot.textContent = formatINR(fin.totalExpenses);

      const container = document.getElementById("expenses-list-container");
      if (!container) return;

      container.innerHTML = appState.expenses.map(function (exp) {
        return `
          <div class="bg-[#063b2b] border border-[#d4af37]/55 rounded-2xl p-3.5 shadow space-y-2.5">
            <div class="flex items-start justify-between gap-2">
              <div class="min-w-0">
                <div class="text-sm font-black text-white">${escapeHTML(exp.itemsPurpose)}</div>
                <div class="text-xs text-emerald-200 mt-0.5">📅 ${escapeHTML(exp.date)} • 👤 ${escapeHTML(exp.spender)} → 📍 ${escapeHTML(exp.paidToOrPlace)}</div>
              </div>
              <div class="text-base font-black text-amber-300 shrink-0">-${formatINR(exp.amount)}</div>
            </div>
            <div class="flex flex-wrap gap-2 pt-2 border-t border-emerald-800/80">
              <button type="button" onclick="downloadExpensePaintPNG('${exp.id}')" class="px-3 py-1.5 rounded-xl bg-amber-500/20 border border-amber-400/70 text-amber-200 font-bold text-xs">
                🎨 पेंट रसीद (PNG)
              </button>
              <button type="button" onclick="openEditExpenseModal('${exp.id}')" class="px-3 py-1.5 rounded-xl bg-sky-500/20 border border-sky-400/70 text-sky-200 font-bold text-xs">
                ✏️ एडिट
              </button>
              <button type="button" onclick="deleteExpense('${exp.id}')" class="px-3 py-1.5 rounded-xl bg-red-600/25 border border-red-400/70 text-red-200 font-bold text-xs">
                🗑️ हटाएं
              </button>
            </div>
          </div>
        `;
      }).join("");
    }

    function downloadExpensePaintPNG(expId) {
      const exp = appState.expenses.find(function (e) { return e.id === expId; });
      if (!exp) return;
      try {
        const canvas = document.getElementById("receipt-canvas");
        const ctx = canvas.getContext("2d");
        ctx.fillStyle = "#063b2b";
        ctx.fillRect(0, 0, canvas.width, canvas.height);

        ctx.strokeStyle = "#d4af37";
        ctx.lineWidth = 8;
        ctx.strokeRect(24, 24, canvas.width - 48, canvas.height - 48);

        ctx.fillStyle = "#f5c542";
        ctx.font = "bold 34px Inter, sans-serif";
        ctx.fillText("RAJA BABU DIGITAL KHATA", 65, 95);

        ctx.fillStyle = "#a7f3d0";
        ctx.font = "20px Inter, sans-serif";
        ctx.fillText("Expense Paint Receipt • " + getAccountLabel(getActiveDeductionAccount()), 65, 132);

        ctx.fillStyle = "#ffffff";
        ctx.font = "bold 24px Inter, sans-serif";
        ctx.fillText("Receipt ID: " + exp.id, 65, 210);
        ctx.fillText("Date: " + exp.date, 65, 255);
        ctx.fillText("Spender: " + exp.spender, 65, 300);
        ctx.fillText("Paid To / Place: " + exp.paidToOrPlace, 65, 345);
        ctx.fillText("Purpose / Items: " + exp.itemsPurpose, 65, 390);

        ctx.fillStyle = "#f5c542";
        ctx.font = "bold 40px Inter, sans-serif";
        ctx.fillText("Amount: " + formatINR(exp.amount), 65, 480);

        const link = document.createElement("a");
        link.download = "Raja-Babu-Receipt-" + exp.id + ".png";
        link.href = canvas.toDataURL("image/png");
        link.click();
        showToast("🎨 पेंट रसीद PNG डाउनलोड हो गई!");
      } catch (e) {
        showToast("⚠️ PNG डाउनलोड में समस्या आई।");
      }
    }

    function openExpenseModal() {
      document.getElementById("expense-modal-title").textContent = "+ नया दैनिक खर्च जोड़ें";
      document.getElementById("exp-edit-id").value = "";
      document.getElementById("exp-date").value = new Date().toISOString().split("T")[0];
      document.getElementById("exp-amount").value = "";
      document.getElementById("exp-spender").value = (appState.session && appState.session.name) || "Raja Babu";
      document.getElementById("exp-paidto").value = "";
      document.getElementById("exp-purpose").value = "";
      document.getElementById("expense-modal").classList.remove("hidden");
    }

    function openEditExpenseModal(id) {
      const exp = appState.expenses.find(function (e) { return e.id === id; });
      if (!exp) return;
      document.getElementById("expense-modal-title").textContent = "✏️ खर्च संपादित करें";
      document.getElementById("exp-edit-id").value = exp.id;
      document.getElementById("exp-date").value = exp.date;
      document.getElementById("exp-amount").value = exp.amount;
      document.getElementById("exp-spender").value = exp.spender;
      document.getElementById("exp-paidto").value = exp.paidToOrPlace;
      document.getElementById("exp-purpose").value = exp.itemsPurpose;
      document.getElementById("expense-modal").classList.remove("hidden");
    }

    function closeExpenseModal() {
      document.getElementById("expense-modal").classList.add("hidden");
    }

    function saveExpense() {
      const editId = document.getElementById("exp-edit-id").value;
      const date = document.getElementById("exp-date").value || new Date().toISOString().split("T")[0];
      const amount = Number(document.getElementById("exp-amount").value) || 0;
      const spender = (document.getElementById("exp-spender").value || "").trim() || "Raja Babu";
      const paidToOrPlace = (document.getElementById("exp-paidto").value || "").trim() || "General";
      const itemsPurpose = (document.getElementById("exp-purpose").value || "").trim() || "Expense";

      if (amount <= 0) {
        showToast("⚠️ कृपया सही राशि दर्ज करें!");
        return;
      }

      if (editId) {
        const idx = appState.expenses.findIndex(function (e) { return e.id === editId; });
        if (idx !== -1) {
          appState.expenses[idx] = { id: editId, date: date, spender: spender, paidToOrPlace: paidToOrPlace, itemsPurpose: itemsPurpose, amount: amount };
        }
      } else {
        appState.expenses.unshift({
          id: "exp-" + Date.now(),
          date: date,
          spender: spender,
          paidToOrPlace: paidToOrPlace,
          itemsPurpose: itemsPurpose,
          amount: amount
        });
      }

      saveState();
      closeExpenseModal();
      renderAll();
      showToast("✅ खर्च सेव हो गया और " + getAccountLabel(getActiveDeductionAccount()) + " बैलेंस अपडेट हो गया!");
    }

    function deleteExpense(id) {
      appState.expenses = appState.expenses.filter(function (e) { return e.id !== id; });
      saveState();
      renderAll();
      showToast("🗑️ खर्च हटा दिया गया।");
    }

    /* Separate PF & Government Income Pool Rendering + Edit + Print Out + Download + Delete */
    function buildSingleIncomeEntryHTML(inc) {
      const accType = inc.accountType === "GOVERNMENT" ? "GOVERNMENT" : "PF";
      const sum = (Number(inc.salary) || 0) + (Number(inc.pfAmount) || 0);
      return `
        <div style="width:100%;max-width:100%;box-sizing:border-box;border:2px solid #000;padding:16px;font-family:sans-serif;color:#000;background:#fff;">
          <h2 style="margin:0 0 6px;font-size:18px;">RAJA BABU DIGITAL KHATA — ${accType === "GOVERNMENT" ? "GOVERNMENT ACCOUNT" : "PF ACCOUNT"} RECEIPT</h2>
          <p style="margin:0 0 12px;font-size:12px;">Entry ID: ${escapeHTML(inc.id)} | Date: ${escapeHTML(inc.date)} | Account: <b>${escapeHTML(getAccountLabel(accType))}</b></p>
          <table style="width:100%;border-collapse:collapse;font-size:12px;margin-bottom:12px;">
            <tbody>
              <tr><th style="border:1px solid #000;padding:6px;text-align:left;">व्यक्ति का नाम</th><td style="border:1px solid #000;padding:6px;">${escapeHTML(inc.personName)}</td></tr>
              <tr><th style="border:1px solid #000;padding:6px;text-align:left;">कंपनी / विभाग</th><td style="border:1px solid #000;padding:6px;">${escapeHTML(inc.companyName)}</td></tr>
              <tr><th style="border:1px solid #000;padding:6px;text-align:left;">बैंक / खाता नंबर</th><td style="border:1px solid #000;padding:6px;">${escapeHTML(inc.bankAccount)}</td></tr>
              <tr><th style="border:1px solid #000;padding:6px;text-align:left;">PF / योजना नंबर</th><td style="border:1px solid #000;padding:6px;">${escapeHTML(inc.pfNumber)}</td></tr>
              <tr><th style="border:1px solid #000;padding:6px;text-align:left;">सैलरी / आय</th><td style="border:1px solid #000;padding:6px;text-align:right;">${formatINR(inc.salary)}</td></tr>
              <tr><th style="border:1px solid #000;padding:6px;text-align:left;">PF / अतिरिक्त राशि</th><td style="border:1px solid #000;padding:6px;text-align:right;">${formatINR(inc.pfAmount)}</td></tr>
            </tbody>
          </table>
          <div class="print-total-box" style="padding:10px;border:1.5px solid #000;text-align:right;font-size:15px;font-weight:bold;">
            कुल जोड़ी गई राशि (TOTAL ADDED): ${formatINR(sum)}
          </div>
        </div>
      `;
    }

    function printSingleIncomeEntry(incId) {
      const inc = appState.incomes.find(function (i) { return i.id === incId; });
      if (!inc) return;
      const prefix = inc.accountType === "GOVERNMENT" ? "Govt-Account" : "PF-Account";
      triggerPrintDocument(buildSingleIncomeEntryHTML(inc), prefix + " - " + inc.id, prefix + "-" + inc.id + ".html");
    }

    function downloadSingleIncomeEntry(incId) {
      const inc = appState.incomes.find(function (i) { return i.id === incId; });
      if (!inc) return;
      const prefix = inc.accountType === "GOVERNMENT" ? "Govt-Account" : "PF-Account";
      saveHTMLDownload(prefix + "-" + inc.id + ".html", buildSingleIncomeEntryHTML(inc));
    }

    function openEditIncomeModal(incId) {
      const inc = appState.incomes.find(function (i) { return i.id === incId; });
      if (!inc) return;
      document.getElementById("income-modal-title").textContent = "✏️ खाता एंट्री संपादित करें";
      document.getElementById("inc-edit-id").value = inc.id;
      document.getElementById("inc-account-type").value = inc.accountType === "GOVERNMENT" ? "GOVERNMENT" : "PF";
      document.getElementById("inc-date").value = inc.date || new Date().toISOString().split("T")[0];
      document.getElementById("inc-salary").value = inc.salary || 0;
      document.getElementById("inc-pfamount").value = inc.pfAmount || 0;
      document.getElementById("inc-person").value = inc.personName || "Raja babu";
      document.getElementById("inc-company").value = inc.companyName || "HIREZY INNOVATIONS PRIVATE LIMITED";
      document.getElementById("inc-bank").value = inc.bankAccount || "0000";
      document.getElementById("inc-pfno").value = inc.pfNumber || "00000";
      document.getElementById("income-modal").classList.remove("hidden");
    }

    function deleteIncomeEntry(incId) {
      appState.incomes = appState.incomes.filter(function (i) { return i.id !== incId; });
      saveState();
      renderAll();
      showToast("🗑️ खाता एंट्री हटा दी गई।");
    }

    function renderIncomeCardHTML(inc) {
      const sum = (Number(inc.salary) || 0) + (Number(inc.pfAmount) || 0);
      return `
        <div class="bg-[#063b2b] border border-[#d4af37]/55 rounded-2xl p-3 shadow space-y-2">
          <div class="flex items-start justify-between gap-2">
            <div class="min-w-0">
              <div class="text-xs sm:text-sm font-black text-amber-300 truncate">${escapeHTML(inc.companyName)}</div>
              <div class="text-[11px] text-emerald-200 mt-0.5">👤 ${escapeHTML(inc.personName)} • 📅 ${escapeHTML(inc.date)} • No: ${escapeHTML(inc.pfNumber)}</div>
            </div>
            <div class="text-sm sm:text-base font-black text-lime-300 shrink-0">+${formatINR(sum)}</div>
          </div>
          <div class="flex flex-wrap gap-1.5 pt-2 border-t border-emerald-800/80">
            <button type="button" onclick="openEditIncomeModal('${inc.id}')" class="px-2.5 py-1 rounded-xl bg-sky-500/20 border border-sky-400/70 text-sky-200 font-bold text-[11px]">
              ✏️ एडिट
            </button>
            <button type="button" onclick="printSingleIncomeEntry('${inc.id}')" class="px-2.5 py-1 rounded-xl gold-pill font-black text-[11px]">
              🖨️ प्रिंट आउट
            </button>
            <button type="button" onclick="downloadSingleIncomeEntry('${inc.id}')" class="px-2.5 py-1 rounded-xl bg-emerald-900 border border-[#d4af37] text-amber-200 font-bold text-[11px]">
              📥 डाउनलोड
            </button>
            <button type="button" onclick="deleteIncomeEntry('${inc.id}')" class="px-2.5 py-1 rounded-xl bg-red-600/25 border border-red-400/70 text-red-200 font-bold text-[11px]">
              🗑️ हटाएं
            </button>
          </div>
        </div>
      `;
    }

    function renderIncomeList(fin) {
      const activeAcc = fin.activeDeductionAccount || getActiveDeductionAccount();
      const indicator = document.getElementById("permanent-account-indicator");
      const pfBtn = document.getElementById("select-deduct-PF");
      const govBtn = document.getElementById("select-deduct-GOVERNMENT");
      const pfSelBal = document.getElementById("pf-selector-balance");
      const govSelBal = document.getElementById("gov-selector-balance");

      if (indicator) {
        indicator.textContent = "स्थायी चयन: " + getAccountLabel(activeAcc);
      }
      if (pfSelBal) pfSelBal.textContent = formatINR(fin.pfRemaining);
      if (govSelBal) govSelBal.textContent = formatINR(fin.govRemaining);

      if (pfBtn) {
        pfBtn.className = activeAcc === "PF"
          ? "py-2.5 px-3 rounded-xl font-black text-xs sm:text-sm border-2 border-lime-300 gold-pill transition flex items-center justify-between"
          : "py-2.5 px-3 rounded-xl font-black text-xs sm:text-sm border-2 border-[#d4af37]/40 bg-[#04241a] text-emerald-200 transition flex items-center justify-between";
      }
      if (govBtn) {
        govBtn.className = activeAcc === "GOVERNMENT"
          ? "py-2.5 px-3 rounded-xl font-black text-xs sm:text-sm border-2 border-lime-300 gold-pill transition flex items-center justify-between"
          : "py-2.5 px-3 rounded-xl font-black text-xs sm:text-sm border-2 border-[#d4af37]/40 bg-[#04241a] text-emerald-200 transition flex items-center justify-between";
      }

      const pfBig = document.getElementById("pf-account-pool-big");
      const pfSub = document.getElementById("pf-account-remaining-sub");
      const govBig = document.getElementById("gov-account-pool-big");
      const govSub = document.getElementById("gov-account-remaining-sub");
      const big = document.getElementById("income-pool-big");
      const sub = document.getElementById("income-remaining-sub");

      if (pfBig) pfBig.textContent = formatINR(fin.pfPool);
      if (pfSub) pfSub.textContent = "शेष PF बैलेंस: " + formatINR(fin.pfRemaining) + (activeAcc === "PF" ? " • [Active]" : "");
      if (govBig) govBig.textContent = formatINR(fin.govPool);
      if (govSub) govSub.textContent = "शेष Govt बैलेंस: " + formatINR(fin.govRemaining) + (activeAcc === "GOVERNMENT" ? " • [Active]" : "");
      if (big) big.textContent = "कुल पूल: " + formatINR(fin.totalIncomePool) + " (PF: " + formatINR(fin.pfPool) + " | Govt: " + formatINR(fin.govPool) + ")";
      if (sub) sub.textContent = "कुल शेष: " + formatINR(fin.remainingBaki);

      const pfListEl = document.getElementById("pf-income-list-container");
      const govListEl = document.getElementById("gov-income-list-container");

      const pfEntries = appState.incomes.filter(function (i) { return (i.accountType || "PF") !== "GOVERNMENT"; });
      const govEntries = appState.incomes.filter(function (i) { return i.accountType === "GOVERNMENT"; });

      if (pfListEl) {
        pfListEl.innerHTML = pfEntries.length
          ? pfEntries.map(renderIncomeCardHTML).join("")
          : `<div class="text-xs text-emerald-300/80 text-center py-4 bg-[#042219] rounded-xl border border-emerald-800/60">PF खाते में कोई एंट्री नहीं है।</div>`;
      }
      if (govListEl) {
        govListEl.innerHTML = govEntries.length
          ? govEntries.map(renderIncomeCardHTML).join("")
          : `<div class="text-xs text-emerald-300/80 text-center py-4 bg-[#042219] rounded-xl border border-emerald-800/60">Government खाते में कोई एंट्री नहीं है।</div>`;
      }
    }

    function openIncomeModal(defaultAccountType) {
      const chosenType = defaultAccountType === "GOVERNMENT" ? "GOVERNMENT" : (defaultAccountType === "PF" ? "PF" : getActiveDeductionAccount());
      document.getElementById("income-modal-title").textContent = "+ " + getAccountLabel(chosenType) + " में पैसा जोड़ें";
      document.getElementById("inc-edit-id").value = "";
      document.getElementById("inc-account-type").value = chosenType;
      document.getElementById("inc-date").value = new Date().toISOString().split("T")[0];
      document.getElementById("inc-salary").value = "";
      document.getElementById("inc-pfamount").value = "0";
      document.getElementById("inc-person").value = (appState.session && appState.session.name) || "Raja babu";
      document.getElementById("inc-company").value = chosenType === "GOVERNMENT" ? "GOVERNMENT ACCOUNT / SCHEME" : "HIREZY INNOVATIONS PRIVATE LIMITED";
      document.getElementById("inc-bank").value = "0000";
      document.getElementById("inc-pfno").value = "00000";
      document.getElementById("income-modal").classList.remove("hidden");
    }

    function closeIncomeModal() {
      document.getElementById("income-modal").classList.add("hidden");
    }

    function saveIncome() {
      const editId = document.getElementById("inc-edit-id").value;
      const accountType = document.getElementById("inc-account-type").value === "GOVERNMENT" ? "GOVERNMENT" : "PF";
      const date = document.getElementById("inc-date").value || new Date().toISOString().split("T")[0];
      const salary = Number(document.getElementById("inc-salary").value) || 0;
      const pfAmount = Number(document.getElementById("inc-pfamount").value) || 0;
      const personName = (document.getElementById("inc-person").value || "").trim() || "Raja babu";
      const companyName = (document.getElementById("inc-company").value || "").trim() || (accountType === "GOVERNMENT" ? "GOVERNMENT ACCOUNT" : "HIREZY INNOVATIONS PRIVATE LIMITED");
      const bankAccount = (document.getElementById("inc-bank").value || "").trim() || "0000";
      const pfNumber = (document.getElementById("inc-pfno").value || "").trim() || "00000";

      if (salary <= 0 && pfAmount <= 0) {
        showToast("⚠️ कृपया राशि दर्ज करें!");
        return;
      }

      if (editId) {
        const idx = appState.incomes.findIndex(function (i) { return i.id === editId; });
        if (idx !== -1) {
          appState.incomes[idx] = {
            ...appState.incomes[idx],
            accountType: accountType,
            date: date,
            salary: salary,
            pfAmount: pfAmount,
            personName: personName,
            companyName: companyName,
            bankAccount: bankAccount,
            pfNumber: pfNumber
          };
          showToast("✅ " + getAccountLabel(accountType) + " की एंट्री अपडेट हो गई!");
        }
      } else {
        appState.incomes.unshift({
          id: "inc-" + Date.now(),
          accountType: accountType,
          date: date,
          personName: personName,
          address: "Bikram pur bande",
          companyName: companyName,
          salary: salary,
          bankAccount: bankAccount,
          pfNumber: pfNumber,
          pfAmount: pfAmount
        });
        showToast("✅ " + getAccountLabel(accountType) + " में राशि जुड़ गई!");
      }

      saveState();
      closeIncomeModal();
      renderAll();
    }

    /* Loans Section: + ब्याज, + लोन जोड़ें, मूलधन जमा, एडिट, प्रिंट आउट, डाउनलोड */
    function getLoanMetrics(ln) {
      const principal = Number(ln.principal) || 0;
      const interestAdded = Number(ln.interestAdded) || 0;
      const jamaPaid = Number(ln.jamaPaid) || 0;
      const totalDue = Math.max(0, principal + interestAdded - jamaPaid);
      return { principal: principal, interestAdded: interestAdded, jamaPaid: jamaPaid, totalDue: totalDue };
    }

    function renderLoansList(fin) {
      const tabTot = document.getElementById("loans-tab-total");
      if (tabTot) tabTot.textContent = formatINR(fin.totalLoanPrincipal);

      const container = document.getElementById("loans-list-container");
      if (!container) return;

      container.innerHTML = appState.loans.map(function (ln) {
        const m = getLoanMetrics(ln);
        return `
          <div class="bg-[#063b2b] border border-[#d4af37]/60 rounded-2xl p-4 shadow-lg space-y-3">
            <div class="flex items-start justify-between gap-2">
              <div>
                <div class="text-sm sm:text-base font-black text-amber-300">👤 ${escapeHTML(ln.name)}</div>
                <div class="text-xs text-emerald-200">📞 ${escapeHTML(ln.mobile)} • 📍 ${escapeHTML(ln.address)}</div>
                <div class="text-[11px] text-emerald-300 mt-0.5">प्रकार: <b>${escapeHTML(ln.loanType)}</b> • ब्याज दर: <b>${ln.interestRate}%</b></div>
              </div>
              <div class="text-right shrink-0">
                <div class="text-[10px] text-emerald-200">शेष बकाया</div>
                <div class="text-base sm:text-lg font-black text-amber-300">${formatINR(m.totalDue)}</div>
              </div>
            </div>

            <div class="grid grid-cols-3 gap-2 bg-[#042219] border border-emerald-800/80 rounded-xl p-2 text-center text-[11px]">
              <div>
                <div class="text-emerald-300">मूलधन</div>
                <div class="font-black text-white">${formatINR(m.principal)}</div>
              </div>
              <div>
                <div class="text-emerald-300">ब्याज जुड़ा</div>
                <div class="font-black text-lime-300">+${formatINR(m.interestAdded)}</div>
              </div>
              <div>
                <div class="text-emerald-300">मूलधन जमा</div>
                <div class="font-black text-sky-300">-${formatINR(m.jamaPaid)}</div>
              </div>
            </div>

            <div class="flex flex-wrap gap-1.5 pt-1">
              <button type="button" onclick="openLoanActionModal('${ln.id}', 'byaj')" class="px-2.5 py-1.5 rounded-xl bg-amber-500/20 border border-amber-400/70 text-amber-200 font-extrabold text-[11px]">
                📈 + ब्याज
              </button>
              <button type="button" onclick="openLoanActionModal('${ln.id}', 'add_loan')" class="px-2.5 py-1.5 rounded-xl bg-rose-500/20 border border-rose-400/70 text-rose-200 font-extrabold text-[11px]">
                💸 + लोन जोड़ें
              </button>
              <button type="button" onclick="openLoanActionModal('${ln.id}', 'jama')" class="px-2.5 py-1.5 rounded-xl bg-emerald-500/20 border border-emerald-400/70 text-lime-200 font-extrabold text-[11px]">
                💰 मूलधन जमा
              </button>
              <button type="button" onclick="openEditLoanModal('${ln.id}')" class="px-2.5 py-1.5 rounded-xl bg-sky-500/20 border border-sky-400/70 text-sky-200 font-extrabold text-[11px]">
                ✏️ एडिट
              </button>
              <button type="button" onclick="printSingleLoanProfile('${ln.id}')" class="px-2.5 py-1.5 rounded-xl gold-pill font-black text-[11px]">
                🖨️ प्रिंट आउट
              </button>
              <button type="button" onclick="downloadSingleLoanProfile('${ln.id}')" class="px-2.5 py-1.5 rounded-xl bg-emerald-900 border border-[#d4af37] text-amber-200 font-extrabold text-[11px]">
                📥 डाउनलोड
              </button>
            </div>
          </div>
        `;
      }).join("");
    }

    function openLoanModal() {
      document.getElementById("loan-modal-title").textContent = "+ नया लोन प्रोफ़ाइल रजिस्टर करें";
      document.getElementById("ln-edit-id").value = "";
      document.getElementById("ln-name").value = "";
      document.getElementById("ln-mobile").value = "";
      document.getElementById("ln-amount").value = "";
      document.getElementById("ln-type").value = "सामाजिक";
      document.getElementById("ln-rate").value = "5";
      document.getElementById("ln-address").value = "";
      document.getElementById("loan-modal").classList.remove("hidden");
    }

    function openEditLoanModal(id) {
      const ln = appState.loans.find(function (l) { return l.id === id; });
      if (!ln) return;
      document.getElementById("loan-modal-title").textContent = "✏️ लोन प्रोफ़ाइल संपादित करें";
      document.getElementById("ln-edit-id").value = ln.id;
      document.getElementById("ln-name").value = ln.name;
      document.getElementById("ln-mobile").value = ln.mobile;
      document.getElementById("ln-amount").value = ln.principal;
      document.getElementById("ln-type").value = ln.loanType || "सामाजिक";
      document.getElementById("ln-rate").value = ln.interestRate || 0;
      document.getElementById("ln-address").value = ln.address || "";
      document.getElementById("loan-modal").classList.remove("hidden");
    }

    function closeLoanModal() {
      document.getElementById("loan-modal").classList.add("hidden");
    }

    function saveLoan() {
      const editId = document.getElementById("ln-edit-id").value;
      const name = (document.getElementById("ln-name").value || "").trim();
      const mobile = (document.getElementById("ln-mobile").value || "").trim() || "0000000000";
      const principal = Number(document.getElementById("ln-amount").value) || 0;
      const loanType = document.getElementById("ln-type").value;
      const interestRate = Number(document.getElementById("ln-rate").value) || 0;
      const address = (document.getElementById("ln-address").value || "").trim() || "-";

      if (!name || principal <= 0) {
        showToast("⚠️ कृपया नाम और मूलधन राशि दर्ज करें!");
        return;
      }

      if (editId) {
        const idx = appState.loans.findIndex(function (l) { return l.id === editId; });
        if (idx !== -1) {
          appState.loans[idx] = {
            ...appState.loans[idx],
            name: name,
            mobile: mobile,
            principal: principal,
            loanType: loanType,
            interestRate: interestRate,
            address: address
          };
          showToast("✅ लोन प्रोफ़ाइल अपडेट हो गई!");
        }
      } else {
        const today = new Date().toISOString().split("T")[0];
        appState.loans.unshift({
          id: "ln-" + Date.now(),
          name: name,
          mobile: mobile,
          address: address,
          principal: principal,
          interestAdded: 0,
          jamaPaid: 0,
          interestPaid: 0,
          loanType: loanType,
          interestRate: interestRate,
          note: "",
          history: [{ date: today, type: "प्रोफ़ाइल रजिस्टर (खाते से नहीं कटा)", amount: principal }]
        });
        showToast("✅ लोन प्रोफ़ाइल रजिस्टर हो गई (स्थायी खाते से नहीं कटा)!");
      }

      saveState();
      closeLoanModal();
      renderAll();
    }

    function openLoanActionModal(loanId, actionType) {
      const ln = appState.loans.find(function (l) { return l.id === loanId; });
      if (!ln) return;
      const m = getLoanMetrics(ln);
      document.getElementById("la-loan-id").value = loanId;
      document.getElementById("la-type").value = actionType;
      document.getElementById("la-date").value = new Date().toISOString().split("T")[0];
      document.getElementById("la-amount").value = "";
      document.getElementById("la-remark").value = "";

      document.getElementById("la-borrower-summary").innerHTML = `
        <div class="font-black text-amber-300 text-sm">👤 ${escapeHTML(ln.name)}</div>
        <div class="text-emerald-200">मूलधन: <b>${formatINR(m.principal)}</b> | ब्याज जुड़ा: <b>${formatINR(m.interestAdded)}</b> | जमा: <b>${formatINR(m.jamaPaid)}</b></div>
        <div class="text-white font-extrabold">शेष बकाया: <span class="text-amber-300">${formatINR(m.totalDue)}</span> (${ln.interestRate}%)</div>
      `;

      const rateBox = document.getElementById("la-rate-box");
      const pfNotice = document.getElementById("la-pf-notice");
      const titleEl = document.getElementById("loan-action-title");
      const labelEl = document.getElementById("la-amount-label");
      const btnEl = document.getElementById("la-submit-btn");
      const activeAccLabel = getAccountLabel(getActiveDeductionAccount());

      rateBox.classList.add("hidden");
      pfNotice.classList.remove("hidden");

      if (actionType === "byaj") {
        titleEl.textContent = "📈 ब्याज जोड़ें / जमा करें (" + activeAccLabel + " से कटेगा)";
        labelEl.textContent = "ब्याज राशि (₹)";
        document.getElementById("la-new-rate").value = ln.interestRate;
        rateBox.classList.remove("hidden");
        pfNotice.textContent = "⚡ यह ब्याज राशि सीधे आपके " + activeAccLabel + " बैलेंस से घटेगी।";
        btnEl.textContent = "ब्याज दर्ज करें (" + activeAccLabel + " से घटाएं)";
      } else if (actionType === "add_loan") {
        titleEl.textContent = "💸 लोन जोड़ें / बकाया भरें (" + activeAccLabel + " से कटेगा)";
        labelEl.textContent = "बकाया / अतिरिक्त लोन राशि (₹)";
        pfNotice.textContent = "⚡ यह बकाया/लोन राशि सीधे आपके " + activeAccLabel + " बैलेंस से घटेगी।";
        btnEl.textContent = "बकाया भरें (" + activeAccLabel + " से घटाएं)";
      } else {
        titleEl.textContent = "💰 मूलधन जमा करें (" + activeAccLabel + " से कटेगा)";
        labelEl.textContent = "मूलधन जमा राशि (₹)";
        pfNotice.textContent = "⚡ यह मूलधन जमा राशि सीधे आपके " + activeAccLabel + " बैलेंस से घटेगी।";
        btnEl.textContent = "मूलधन जमा करें (" + activeAccLabel + " से घटाएं)";
      }

      document.getElementById("loan-action-modal").classList.remove("hidden");
    }

    function autoCalcMonthlyInterest() {
      const loanId = document.getElementById("la-loan-id").value;
      const ln = appState.loans.find(function (l) { return l.id === loanId; });
      if (!ln) return;
      const rate = Number(document.getElementById("la-new-rate").value) || Number(ln.interestRate) || 0;
      const m = getLoanMetrics(ln);
      const active = Math.max(0, m.principal - m.jamaPaid);
      document.getElementById("la-amount").value = Math.round((active * rate) / 100);
      document.getElementById("la-remark").value = rate + "% मासिक ब्याज";
    }

    function closeLoanActionModal() {
      document.getElementById("loan-action-modal").classList.add("hidden");
    }

    function submitLoanAction() {
      const loanId = document.getElementById("la-loan-id").value;
      const actionType = document.getElementById("la-type").value;
      const date = document.getElementById("la-date").value || new Date().toISOString().split("T")[0];
      const amount = Number(document.getElementById("la-amount").value) || 0;
      const remark = (document.getElementById("la-remark").value || "").trim();
      const spenderName = (appState.session && appState.session.name) || "Raja Babu";
      const activeAccLabel = getAccountLabel(getActiveDeductionAccount());

      const idx = appState.loans.findIndex(function (l) { return l.id === loanId; });
      if (idx === -1) return;
      const ln = appState.loans[idx];
      ln.history = Array.isArray(ln.history) ? ln.history : [];

      if (actionType === "byaj") {
        const newRate = Number(document.getElementById("la-new-rate").value);
        if (!isNaN(newRate)) ln.interestRate = newRate;
        if (amount <= 0) {
          showToast("⚠️ कृपया ब्याज राशि लिखें!");
          return;
        }
        ln.interestAdded = (Number(ln.interestAdded) || 0) + amount;
        ln.interestPaid = (Number(ln.interestPaid) || 0) + amount;
        ln.history.push({ date: date, type: "ब्याज जमा (" + ln.interestRate + "% - " + activeAccLabel + " से कटा)" + (remark ? " - " + remark : ""), amount: amount });
        appState.expenses.unshift({
          id: "exp-" + Date.now(),
          date: date,
          spender: spenderName,
          paidToOrPlace: ln.name,
          itemsPurpose: "Byaj Jama (" + ln.name + ")" + (remark ? " - " + remark : ""),
          amount: amount
        });
        showToast("📈 ब्याज दर्ज हो गया और " + activeAccLabel + " से कट गया!");
      } else if (actionType === "add_loan") {
        if (amount <= 0) {
          showToast("⚠️ कृपया बकाया/लोन राशि लिखें!");
          return;
        }
        ln.principal = (Number(ln.principal) || 0) + amount;
        ln.history.push({ date: date, type: "बकाया / अतिरिक्त लोन (" + activeAccLabel + " से कटा)" + (remark ? " - " + remark : ""), amount: amount });
        appState.expenses.unshift({
          id: "exp-" + Date.now(),
          date: date,
          spender: spenderName,
          paidToOrPlace: ln.name,
          itemsPurpose: "Bakaya / Loan Paid (" + ln.name + ")" + (remark ? " - " + remark : ""),
          amount: amount
        });
        showToast("💸 बकाया भरा गया और " + activeAccLabel + " से कट गया!");
      } else {
        if (amount <= 0) {
          showToast("⚠️ कृपया मूलधन जमा राशि लिखें!");
          return;
        }
        ln.jamaPaid = (Number(ln.jamaPaid) || 0) + amount;
        ln.history.push({ date: date, type: "मूलधन जमा (" + activeAccLabel + " से कटा)" + (remark ? " - " + remark : ""), amount: amount });
        appState.expenses.unshift({
          id: "exp-" + Date.now(),
          date: date,
          spender: spenderName,
          paidToOrPlace: ln.name,
          itemsPurpose: "Muldhan Jama (" + ln.name + ")" + (remark ? " - " + remark : ""),
          amount: amount
        });
        showToast("💰 मूलधन जमा दर्ज हो गया और " + activeAccLabel + " से कट गया!");
      }

      saveState();
      closeLoanActionModal();
      renderAll();
    }

    /* Insurance Policy (बीमा पॉलिसी) & EMI Engine */
    function getInsuranceMetrics(pol) {
      const baseAmount = Number(pol.baseAmount) || 0;
      const interestAmount = Number(pol.interestAmount) || 0;
      const totalPolicyValue = baseAmount + interestAmount;
      const emiPaid = Number(pol.emiPaid) || 0;
      const emiInterestPaid = Number(pol.emiInterestPaid) || 0;
      const remainingBalance = Math.max(0, totalPolicyValue - emiPaid);
      return {
        baseAmount: baseAmount,
        interestAmount: interestAmount,
        totalPolicyValue: totalPolicyValue,
        emiPaid: emiPaid,
        emiInterestPaid: emiInterestPaid,
        remainingBalance: remainingBalance
      };
    }

    function buildPolicyRecordFromValues(vals, existingId) {
      const today = new Date().toISOString().split("T")[0];
      const existing = existingId ? (appState.insurances || []).find(function (p) { return p.id === existingId; }) : null;
      return {
        id: existing ? existing.id : ("pol-" + Date.now()),
        createdDate: existing ? existing.createdDate : today,
        companyName: vals.companyName,
        companyAddress: vals.companyAddress,
        holderName: vals.holderName,
        holderAddress: vals.holderAddress,
        holderMobile: vals.holderMobile,
        policyNumber: vals.policyNumber || ("POL-" + String(Date.now()).slice(-6)),
        policyType: vals.policyType || "जीवन बीमा (Life / LIC)",
        baseAmount: vals.baseAmount,
        interestAmount: vals.interestAmount,
        emiPaid: existing ? (Number(existing.emiPaid) || 0) : 0,
        emiInterestPaid: existing ? (Number(existing.emiInterestPaid) || 0) : 0,
        emiHistory: existing && Array.isArray(existing.emiHistory)
          ? existing.emiHistory
          : [{ date: today, receiptNo: "REG-00", amount: 0, interestPart: 0, note: "पॉलिसी पंजीकृत (खाते से राशि नहीं कटी)" }]
      };
    }

    function clearInlineInsuranceForm() {
      document.getElementById("ins-company-name").value = "";
      document.getElementById("ins-company-address").value = "";
      document.getElementById("ins-holder-name").value = "";
      document.getElementById("ins-holder-address").value = "";
      document.getElementById("ins-holder-mobile").value = "";
      document.getElementById("ins-policy-no").value = "";
      document.getElementById("ins-policy-type").value = "जीवन बीमा (Life / LIC)";
      document.getElementById("ins-base-amount").value = "";
      document.getElementById("ins-interest-amount").value = "0";
    }

    function submitInlineInsuranceForm() {
      const companyName = (document.getElementById("ins-company-name").value || "").trim();
      const companyAddress = (document.getElementById("ins-company-address").value || "").trim();
      const holderName = (document.getElementById("ins-holder-name").value || "").trim();
      const holderAddress = (document.getElementById("ins-holder-address").value || "").trim();
      const holderMobile = (document.getElementById("ins-holder-mobile").value || "").trim();
      const policyNumber = (document.getElementById("ins-policy-no").value || "").trim();
      const policyType = document.getElementById("ins-policy-type").value;
      const baseAmount = Number(document.getElementById("ins-base-amount").value) || 0;
      const interestAmount = Number(document.getElementById("ins-interest-amount").value) || 0;

      if (!companyName || !companyAddress || !holderName || !holderAddress || !holderMobile || baseAmount <= 0) {
        showToast("⚠️ कृपया कंपनी नाम, पता, व्यक्ति नाम, पता, मोबाइल और बीमा राशि भरें!");
        return;
      }

      if (!Array.isArray(appState.insurances)) appState.insurances = [];
      const rec = buildPolicyRecordFromValues({
        companyName: companyName,
        companyAddress: companyAddress,
        holderName: holderName,
        holderAddress: holderAddress,
        holderMobile: holderMobile,
        policyNumber: policyNumber,
        policyType: policyType,
        baseAmount: baseAmount,
        interestAmount: interestAmount
      }, null);

      appState.insurances.unshift(rec);
      saveState();
      clearInlineInsuranceForm();
      renderAll();
      showToast("✅ बीमा पॉलिसी दर्ज हो गई! (खाते से राशि नहीं कटी — EMI भरने पर कटेगी)");
    }

    function openInsuranceModal() {
      document.getElementById("insurance-modal-title").textContent = "🛡️ नई बीमा पॉलिसी पंजीकरण (सरकारी फ़ॉर्म)";
      document.getElementById("ins-edit-id").value = "";
      document.getElementById("m-ins-company-name").value = "";
      document.getElementById("m-ins-company-address").value = "";
      document.getElementById("m-ins-holder-name").value = (appState.session && appState.session.name) || "";
      document.getElementById("m-ins-holder-address").value = "";
      document.getElementById("m-ins-holder-mobile").value = (appState.session && appState.session.mobile) || "";
      document.getElementById("m-ins-policy-no").value = "";
      document.getElementById("m-ins-policy-type").value = "जीवन बीमा (Life / LIC)";
      document.getElementById("m-ins-base-amount").value = "";
      document.getElementById("m-ins-interest-amount").value = "0";
      document.getElementById("insurance-modal").classList.remove("hidden");
    }

    function openEditInsuranceModal(polId) {
      const pol = (appState.insurances || []).find(function (p) { return p.id === polId; });
      if (!pol) return;
      document.getElementById("insurance-modal-title").textContent = "✏️ बीमा पॉलिसी संपादित करें";
      document.getElementById("ins-edit-id").value = pol.id;
      document.getElementById("m-ins-company-name").value = pol.companyName || "";
      document.getElementById("m-ins-company-address").value = pol.companyAddress || "";
      document.getElementById("m-ins-holder-name").value = pol.holderName || "";
      document.getElementById("m-ins-holder-address").value = pol.holderAddress || "";
      document.getElementById("m-ins-holder-mobile").value = pol.holderMobile || "";
      document.getElementById("m-ins-policy-no").value = pol.policyNumber || "";
      document.getElementById("m-ins-policy-type").value = pol.policyType || "जीवन बीमा (Life / LIC)";
      document.getElementById("m-ins-base-amount").value = pol.baseAmount || 0;
      document.getElementById("m-ins-interest-amount").value = pol.interestAmount || 0;
      document.getElementById("insurance-modal").classList.remove("hidden");
    }

    function closeInsuranceModal() {
      document.getElementById("insurance-modal").classList.add("hidden");
    }

    function saveInsuranceModal() {
      const editId = (document.getElementById("ins-edit-id").value || "").trim();
      const companyName = (document.getElementById("m-ins-company-name").value || "").trim();
      const companyAddress = (document.getElementById("m-ins-company-address").value || "").trim();
      const holderName = (document.getElementById("m-ins-holder-name").value || "").trim();
      const holderAddress = (document.getElementById("m-ins-holder-address").value || "").trim();
      const holderMobile = (document.getElementById("m-ins-holder-mobile").value || "").trim();
      const policyNumber = (document.getElementById("m-ins-policy-no").value || "").trim();
      const policyType = document.getElementById("m-ins-policy-type").value;
      const baseAmount = Number(document.getElementById("m-ins-base-amount").value) || 0;
      const interestAmount = Number(document.getElementById("m-ins-interest-amount").value) || 0;

      if (!companyName || !companyAddress || !holderName || !holderAddress || !holderMobile || baseAmount <= 0) {
        showToast("⚠️ कृपया सभी अनिवार्य विवरण व बीमा राशि भरें!");
        return;
      }

      if (!Array.isArray(appState.insurances)) appState.insurances = [];

      if (editId) {
        const idx = appState.insurances.findIndex(function (p) { return p.id === editId; });
        if (idx !== -1) {
          appState.insurances[idx] = buildPolicyRecordFromValues({
            companyName: companyName,
            companyAddress: companyAddress,
            holderName: holderName,
            holderAddress: holderAddress,
            holderMobile: holderMobile,
            policyNumber: policyNumber,
            policyType: policyType,
            baseAmount: baseAmount,
            interestAmount: interestAmount
          }, editId);
          showToast("✅ बीमा पॉलिसी अपडेट हो गई!");
        }
      } else {
        appState.insurances.unshift(buildPolicyRecordFromValues({
          companyName: companyName,
          companyAddress: companyAddress,
          holderName: holderName,
          holderAddress: holderAddress,
          holderMobile: holderMobile,
          policyNumber: policyNumber,
          policyType: policyType,
          baseAmount: baseAmount,
          interestAmount: interestAmount
        }, null));
        showToast("✅ बीमा पॉलिसी पंजीकृत हो गई! (खाते से राशि नहीं कटी)");
      }

      saveState();
      closeInsuranceModal();
      renderAll();
    }

    function deleteInsurancePolicy(polId) {
      appState.insurances = (appState.insurances || []).filter(function (p) { return p.id !== polId; });
      saveState();
      renderAll();
      showToast("🗑️ बीमा पॉलिसी हटा दी गई।");
    }

    function openInsuranceEmiModal(polId) {
      const pol = (appState.insurances || []).find(function (p) { return p.id === polId; });
      if (!pol) return;
      const m = getInsuranceMetrics(pol);
      const activeAccLabel = getAccountLabel(getActiveDeductionAccount());

      document.getElementById("iemi-policy-id").value = pol.id;
      document.getElementById("iemi-date").value = new Date().toISOString().split("T")[0];
      document.getElementById("iemi-amount").value = "";
      document.getElementById("iemi-interest").value = pol.interestAmount || 0;
      document.getElementById("iemi-receipt-no").value = "EMI-" + String(((pol.emiHistory || []).length) + 1).padStart(2, "0");

      document.getElementById("iemi-policy-summary").innerHTML = `
        <div class="font-black text-amber-300 text-sm">🛡️ ${escapeHTML(pol.companyName)} (${escapeHTML(pol.policyNumber)})</div>
        <div class="text-emerald-200">बीमाधारक: <b>${escapeHTML(pol.holderName)}</b> • मोबाइल: <b>${escapeHTML(pol.holderMobile)}</b></div>
        <div class="text-white font-extrabold">कुल बीमा राशि: <b>${formatINR(m.totalPolicyValue)}</b> | जमा EMI: <b class="text-lime-300">${formatINR(m.emiPaid)}</b> | शेष: <b class="text-amber-300">${formatINR(m.remainingBalance)}</b></div>
      `;
      document.getElementById("iemi-deduct-notice").textContent = "⚡ यह EMI राशि खर्च में जुड़ेगी और आपके " + activeAccLabel + " बैलेंस से स्वतः कटेगी।";
      document.getElementById("insurance-emi-modal").classList.remove("hidden");
    }

    function closeInsuranceEmiModal() {
      document.getElementById("insurance-emi-modal").classList.add("hidden");
    }

    function submitInsuranceEmiPayment() {
      const polId = document.getElementById("iemi-policy-id").value;
      const date = document.getElementById("iemi-date").value || new Date().toISOString().split("T")[0];
      const emiAmount = Number(document.getElementById("iemi-amount").value) || 0;
      const interestPart = Number(document.getElementById("iemi-interest").value) || 0;
      const receiptNo = (document.getElementById("iemi-receipt-no").value || "").trim() || "EMI";

      if (emiAmount <= 0) {
        showToast("⚠️ कृपया सही EMI / किस्त राशि दर्ज करें!");
        return;
      }

      const idx = (appState.insurances || []).findIndex(function (p) { return p.id === polId; });
      if (idx === -1) return;
      const pol = appState.insurances[idx];
      const activeAccLabel = getAccountLabel(getActiveDeductionAccount());

      pol.emiPaid = (Number(pol.emiPaid) || 0) + emiAmount;
      pol.emiInterestPaid = (Number(pol.emiInterestPaid) || 0) + interestPart;
      pol.emiHistory = Array.isArray(pol.emiHistory) ? pol.emiHistory : [];
      pol.emiHistory.push({
        date: date,
        receiptNo: receiptNo,
        amount: emiAmount,
        interestPart: interestPart,
        note: "EMI जमा (" + activeAccLabel + " से कटा)"
      });

      appState.expenses.unshift({
        id: "exp-" + Date.now(),
        date: date,
        spender: (appState.session && appState.session.name) || pol.holderName || "Raja Babu",
        paidToOrPlace: pol.companyName,
        itemsPurpose: "Insurance EMI (" + pol.policyNumber + " - " + pol.holderName + ", " + receiptNo + ")",
        amount: emiAmount
      });

      saveState();
      closeInsuranceEmiModal();
      renderAll();
      showToast("💳 EMI जमा हो गई! खर्च जुड़ा और " + activeAccLabel + " से " + formatINR(emiAmount) + " कटा।");
    }

    function buildSingleInsuranceHTML(pol) {
      const m = getInsuranceMetrics(pol);
      const today = new Date().toISOString().split("T")[0];
      return `
        <div style="width:100%;max-width:100%;box-sizing:border-box;border:2px solid #000;padding:16px;font-family:sans-serif;color:#000;background:#fff;">
          <h2 style="margin:0 0 4px;font-size:18px;text-align:center;">RAJA BABU DIGITAL KHATA — INSURANCE POLICY &amp; EMI STATEMENT</h2>
          <p style="margin:0 0 12px;font-size:12px;text-align:center;">Date: ${today} | Policy No: <b>${escapeHTML(pol.policyNumber)}</b> | Type: ${escapeHTML(pol.policyType)}</p>
          <table style="width:100%;border-collapse:collapse;font-size:12px;margin-bottom:12px;">
            <tbody>
              <tr><th style="border:1px solid #000;padding:6px;text-align:left;width:32%;">बीमा कंपनी का नाम</th><td style="border:1px solid #000;padding:6px;">${escapeHTML(pol.companyName)}</td></tr>
              <tr><th style="border:1px solid #000;padding:6px;text-align:left;">बीमा कंपनी का पता</th><td style="border:1px solid #000;padding:6px;">${escapeHTML(pol.companyAddress)}</td></tr>
              <tr><th style="border:1px solid #000;padding:6px;text-align:left;">बीमा लेने वाले का नाम</th><td style="border:1px solid #000;padding:6px;">${escapeHTML(pol.holderName)}</td></tr>
              <tr><th style="border:1px solid #000;padding:6px;text-align:left;">व्यक्ति का पता</th><td style="border:1px solid #000;padding:6px;">${escapeHTML(pol.holderAddress)}</td></tr>
              <tr><th style="border:1px solid #000;padding:6px;text-align:left;">मोबाइल नंबर</th><td style="border:1px solid #000;padding:6px;">${escapeHTML(pol.holderMobile)}</td></tr>
              <tr><th style="border:1px solid #000;padding:6px;text-align:left;">बीमा मूल राशि</th><td style="border:1px solid #000;padding:6px;text-align:right;">${formatINR(m.baseAmount)}</td></tr>
              <tr><th style="border:1px solid #000;padding:6px;text-align:left;">ब्याज / शुल्क राशि</th><td style="border:1px solid #000;padding:6px;text-align:right;">+${formatINR(m.interestAmount)}</td></tr>
              <tr><th style="border:1px solid #000;padding:6px;text-align:left;">कुल जमा EMI</th><td style="border:1px solid #000;padding:6px;text-align:right;">${formatINR(m.emiPaid)}</td></tr>
            </tbody>
          </table>
          <h4 style="margin:8px 0 6px;">EMI / किस्त इतिहास:</h4>
          <table style="width:100%;border-collapse:collapse;font-size:12px;">
            <thead>
              <tr style="background:#eee;">
                <th style="border:1px solid #000;padding:5px;text-align:left;">तारीख</th>
                <th style="border:1px solid #000;padding:5px;text-align:left;">रसीद / विवरण</th>
                <th style="border:1px solid #000;padding:5px;text-align:right;">ब्याज</th>
                <th style="border:1px solid #000;padding:5px;text-align:right;">EMI राशि</th>
              </tr>
            </thead>
            <tbody>
              ${(pol.emiHistory || []).map(function (h) {
                return `<tr>
                  <td style="border:1px solid #000;padding:5px;">${escapeHTML(h.date)}</td>
                  <td style="border:1px solid #000;padding:5px;">${escapeHTML(h.receiptNo || "")} — ${escapeHTML(h.note || "")}</td>
                  <td style="border:1px solid #000;padding:5px;text-align:right;">${formatINR(h.interestPart || 0)}</td>
                  <td style="border:1px solid #000;padding:5px;text-align:right;">${formatINR(h.amount || 0)}</td>
                </tr>`;
              }).join("")}
            </tbody>
          </table>
          <div class="print-total-box" style="margin-top:12px;padding:8px;border:1.5px solid #000;text-align:right;font-size:14px;font-weight:bold;">
            कुल बीमा वैल्यू: ${formatINR(m.totalPolicyValue)} | जमा EMI: ${formatINR(m.emiPaid)} | शेष: ${formatINR(m.remainingBalance)}
          </div>
        </div>
      `;
    }

    function printSingleInsurancePolicy(polId) {
      const pol = (appState.insurances || []).find(function (p) { return p.id === polId; });
      if (!pol) return;
      const safeSlug = (pol.policyNumber || pol.holderName || "Policy").replace(/[^a-zA-Z0-9_-]/g, "_");
      triggerPrintDocument(buildSingleInsuranceHTML(pol), "Insurance Policy - " + pol.policyNumber, "Insurance-" + safeSlug + ".html");
    }

    function downloadSingleInsurancePolicy(polId) {
      const pol = (appState.insurances || []).find(function (p) { return p.id === polId; });
      if (!pol) return;
      const safeSlug = (pol.policyNumber || pol.holderName || "Policy").replace(/[^a-zA-Z0-9_-]/g, "_");
      saveHTMLDownload("Insurance-" + safeSlug + ".html", buildSingleInsuranceHTML(pol));
    }

    function renderInsuranceList(fin) {
      const tabTot = document.getElementById("insurance-tab-total");
      const accPill = document.getElementById("ins-deduct-account-pill");
      if (tabTot) tabTot.textContent = formatINR(fin.totalInsuranceAmount);
      if (accPill) accPill.textContent = "EMI कटौती खाता: " + getAccountLabel(fin.activeDeductionAccount);

      const container = document.getElementById("insurance-list-container");
      if (!container) return;

      const list = appState.insurances || [];
      if (!list.length) {
        container.innerHTML = `<div class="bg-[#052c21] border border-[#d4af37]/40 rounded-2xl p-5 text-center text-xs text-emerald-200">अभी कोई बीमा पॉलिसी दर्ज नहीं है। ऊपर दिए गए सरकारी फ़ॉर्म से बीमा जोड़ें।</div>`;
        return;
      }

      container.innerHTML = list.map(function (pol) {
        const m = getInsuranceMetrics(pol);
        return `
          <div class="bg-[#063b2b] border border-[#d4af37]/60 rounded-2xl p-4 shadow-lg space-y-3">
            <div class="flex items-start justify-between gap-2">
              <div class="min-w-0">
                <div class="text-sm sm:text-base font-black text-amber-300">🛡️ ${escapeHTML(pol.companyName)} <span class="text-xs font-mono text-lime-300">(${escapeHTML(pol.policyNumber)})</span></div>
                <div class="text-[11px] text-emerald-200">🏢 कंपनी पता: ${escapeHTML(pol.companyAddress)}</div>
                <div class="text-xs text-white font-bold mt-1">👤 बीमाधारक: ${escapeHTML(pol.holderName)} • 📞 ${escapeHTML(pol.holderMobile)}</div>
                <div class="text-[11px] text-emerald-300">📍 पता: ${escapeHTML(pol.holderAddress)} • प्रकार: <b>${escapeHTML(pol.policyType)}</b></div>
              </div>
              <div class="text-right shrink-0">
                <div class="text-[10px] text-emerald-200">कुल बीमा + ब्याज</div>
                <div class="text-base sm:text-lg font-black text-amber-300">${formatINR(m.totalPolicyValue)}</div>
              </div>
            </div>

            <div class="grid grid-cols-3 gap-2 bg-[#042219] border border-emerald-800/80 rounded-xl p-2 text-center text-[11px]">
              <div>
                <div class="text-emerald-300">मूल + ब्याज</div>
                <div class="font-black text-white">${formatINR(m.baseAmount)} <span class="text-lime-300">+${formatINR(m.interestAmount)}</span></div>
              </div>
              <div>
                <div class="text-emerald-300">जमा EMI</div>
                <div class="font-black text-lime-300">${formatINR(m.emiPaid)}</div>
              </div>
              <div>
                <div class="text-emerald-300">शेष राशि</div>
                <div class="font-black text-amber-300">${formatINR(m.remainingBalance)}</div>
              </div>
            </div>

            <div class="flex flex-wrap gap-1.5 pt-1">
              <button type="button" onclick="openInsuranceEmiModal('${pol.id}')" class="px-2.5 py-1.5 rounded-xl gold-pill font-black text-[11px]">
                💳 EMI / किस्त भरें
              </button>
              <button type="button" onclick="openEditInsuranceModal('${pol.id}')" class="px-2.5 py-1.5 rounded-xl bg-sky-500/20 border border-sky-400/70 text-sky-200 font-extrabold text-[11px]">
                ✏️ एडिट
              </button>
              <button type="button" onclick="printSingleInsurancePolicy('${pol.id}')" class="px-2.5 py-1.5 rounded-xl bg-amber-500/20 border border-amber-400/70 text-amber-200 font-extrabold text-[11px]">
                🖨️ प्रिंट आउट
              </button>
              <button type="button" onclick="downloadSingleInsurancePolicy('${pol.id}')" class="px-2.5 py-1.5 rounded-xl bg-emerald-900 border border-[#d4af37] text-lime-200 font-extrabold text-[11px]">
                📥 डाउनलोड
              </button>
              <button type="button" onclick="deleteInsurancePolicy('${pol.id}')" class="px-2.5 py-1.5 rounded-xl bg-red-600/25 border border-red-400/70 text-red-200 font-extrabold text-[11px]">
                🗑️ हटाएं
              </button>
            </div>
          </div>
        `;
      }).join("");
    }

    /* Ration Catalog (All 530 Items With Card Photos) & Cart */
    function filterRationCategory(cat) {
      currentRationCategory = cat;
      document.querySelectorAll(".ration-cat-btn").forEach(function (btn) {
        const active = btn.id === "cat-btn-" + cat;
        btn.className = active
          ? "ration-cat-btn px-3 py-1.5 rounded-xl bg-[#d4af37] text-emerald-950 font-black text-xs shrink-0"
          : "ration-cat-btn px-3 py-1.5 rounded-xl bg-emerald-950 border border-[#d4af37]/40 text-emerald-100 font-bold text-xs shrink-0";
      });
      renderRationCatalog();
    }

    function renderRationCatalog() {
      const grid = document.getElementById("ration-grid");
      if (!grid) return;
      const qInp = document.getElementById("global-search-input");
      const q = (qInp ? qInp.value : "").trim().toLowerCase();

      const filtered = appState.shopItems.filter(function (item) {
        const matchCat = currentRationCategory === "ALL" || item.category === currentRationCategory;
        const matchQ = !q || item.name.toLowerCase().includes(q) || item.category.toLowerCase().includes(q);
        return matchCat && matchQ;
      });

      grid.innerHTML = filtered.map(function (item) {
        const inCart = appState.cart.find(function (c) { return c.id === item.id; });
        const photoSrc = item.customPhoto ? item.customPhoto : getItemPhotoDataURI(item);
        return `
          <div class="bg-[#063b2b] border border-[#d4af37]/55 rounded-2xl p-2.5 flex flex-col justify-between shadow space-y-2">
            <div>
              <div class="relative w-full h-24 rounded-xl overflow-hidden border border-[#d4af37]/40 bg-emerald-950 mb-2">
                <img src="${photoSrc}" alt="${escapeHTML(item.name)}" class="w-full h-full object-cover" />
                <button type="button" onclick="openCameraModal('ration', '${item.id}')" class="absolute bottom-1 right-1 px-1.5 py-0.5 rounded bg-black/75 text-amber-300 text-[10px] font-bold border border-amber-400/50" title="फोटो बदलें">📷</button>
              </div>
              <div class="flex items-center justify-between text-[10px] text-emerald-300 font-bold mb-0.5">
                <span>${escapeHTML(item.category)}</span>
                <span class="line-through text-emerald-400/75">MRP ${formatINR(item.mrp)}</span>
              </div>
              <div class="text-xs font-extrabold text-white leading-snug line-clamp-2">${escapeHTML(item.name)}</div>
            </div>
            <div class="flex items-center justify-between pt-1.5 border-t border-emerald-800/80">
              <span class="text-sm font-black text-amber-300">${formatINR(item.rate)}</span>
              ${
                inCart
                  ? `<div class="flex items-center gap-1">
                      <button type="button" onclick="updateCartQty('${item.id}', -1)" class="w-6 h-6 rounded-lg bg-red-600 text-white font-black text-xs">-</button>
                      <span class="text-xs font-black text-white px-1">${inCart.qty}</span>
                      <button type="button" onclick="updateCartQty('${item.id}', 1)" class="w-6 h-6 rounded-lg bg-emerald-500 text-emerald-950 font-black text-xs">+</button>
                    </div>`
                  : `<button type="button" onclick="addToCart('${item.id}')" class="px-2.5 py-1 rounded-xl gold-pill font-black text-[11px]">+ जोड़ें</button>`
              }
            </div>
          </div>
        `;
      }).join("");
    }

    function addToCart(itemId) {
      const ex = appState.cart.find(function (c) { return c.id === itemId; });
      if (ex) ex.qty += 1;
      else appState.cart.push({ id: itemId, qty: 1 });
      saveState();
      renderRationCatalog();
      updateCartUI();
      showToast("🛒 आइटम जोड़ दिया गया!");
    }

    function updateCartQty(itemId, delta) {
      const idx = appState.cart.findIndex(function (c) { return c.id === itemId; });
      if (idx === -1) return;
      appState.cart[idx].qty += delta;
      if (appState.cart[idx].qty <= 0) appState.cart.splice(idx, 1);
      saveState();
      renderRationCatalog();
      updateCartUI();
      renderCartModalItems();
    }

    function getCartDetails() {
      let totalQty = 0;
      let totalPrice = 0;
      const detailed = appState.cart.map(function (c) {
        const item = appState.shopItems.find(function (s) { return s.id === c.id; });
        if (!item) return null;
        const lineTotal = item.rate * c.qty;
        totalQty += c.qty;
        totalPrice += lineTotal;
        return { ...item, qty: c.qty, lineTotal: lineTotal };
      }).filter(Boolean);
      return { detailed: detailed, totalQty: totalQty, totalPrice: totalPrice };
    }

    function updateCartUI() {
      const d = getCartDetails();
      const bar = document.getElementById("ration-cart-bar");
      const badge = document.getElementById("nav-cart-badge");
      if (d.totalQty > 0) {
        if (bar) bar.classList.remove("hidden");
        if (badge) { badge.classList.remove("hidden"); badge.textContent = String(d.totalQty); }
        const cCount = document.getElementById("cart-item-count");
        const cTot = document.getElementById("cart-total-amount");
        if (cCount) cCount.textContent = String(d.totalQty);
        if (cTot) cTot.textContent = formatINR(d.totalPrice);
      } else {
        if (bar) bar.classList.add("hidden");
        if (badge) badge.classList.add("hidden");
      }
    }

    function openCartDrawer() {
      renderCartModalItems();
      document.getElementById("cart-modal").classList.remove("hidden");
    }

    function closeCartDrawer() {
      document.getElementById("cart-modal").classList.add("hidden");
    }

    function renderCartModalItems() {
      const d = getCartDetails();
      const tot = document.getElementById("cart-modal-total");
      const box = document.getElementById("cart-items-list");
      if (tot) tot.textContent = formatINR(d.totalPrice);
      if (!box) return;
      if (d.detailed.length === 0) {
        box.innerHTML = `<div class="text-center text-xs text-emerald-300 py-8">कार्ट खाली है।</div>`;
        return;
      }
      box.innerHTML = d.detailed.map(function (item) {
        return `
          <div class="flex items-center justify-between gap-2 bg-[#042219] border border-emerald-800 rounded-xl p-2.5">
            <div class="min-w-0 flex-1">
              <div class="text-xs font-bold text-white truncate">${escapeHTML(item.name)}</div>
              <div class="text-[11px] text-amber-300 font-bold">${formatINR(item.rate)} × ${item.qty} = ${formatINR(item.lineTotal)}</div>
            </div>
            <div class="flex items-center gap-1.5">
              <button type="button" onclick="updateCartQty('${item.id}', -1)" class="w-6 h-6 rounded bg-red-600 text-white font-black text-xs">-</button>
              <span class="text-xs font-black text-white px-1">${item.qty}</span>
              <button type="button" onclick="updateCartQty('${item.id}', 1)" class="w-6 h-6 rounded bg-emerald-500 text-emerald-950 font-black text-xs">+</button>
            </div>
          </div>
        `;
      }).join("");
    }

    function clearCart() {
      appState.cart = [];
      saveState();
      renderRationCatalog();
      updateCartUI();
      closeCartDrawer();
      showToast("🗑️ कार्ट खाली कर दिया गया।");
    }

    function buildCartBillHTML(itemsList, totalPrice, remainingBaki, dateStr) {
      const holder = (appState.session && appState.session.name) || "Raja Babu";
      return `
        <div style="width:100%;max-width:100%;box-sizing:border-box;border:2px solid #000;padding:16px;font-family:sans-serif;color:#000;background:#fff;">
          <h2 style="text-align:center;margin:0;font-size:18px;">RAJA BABU DIGITAL KHATA — RATION BILL</h2>
          <p style="text-align:center;margin:4px 0 12px;font-size:12px;">Date: ${dateStr} | Holder: ${escapeHTML(holder)} | Account: ${escapeHTML(getAccountLabel(getActiveDeductionAccount()))}</p>
          <table style="width:100%;border-collapse:collapse;font-size:12px;">
            <thead>
              <tr style="background:#eee;">
                <th style="border:1px solid #000;padding:6px;text-align:left;">आइटम</th>
                <th style="border:1px solid #000;padding:6px;text-align:center;">मात्रा</th>
                <th style="border:1px solid #000;padding:6px;text-align:right;">रेट</th>
                <th style="border:1px solid #000;padding:6px;text-align:right;">कुल</th>
              </tr>
            </thead>
            <tbody>
              ${itemsList.map(function (it) {
                return `<tr>
                  <td style="border:1px solid #000;padding:6px;word-break:break-word;">${escapeHTML(it.name)}</td>
                  <td style="border:1px solid #000;padding:6px;text-align:center;">${it.qty}</td>
                  <td style="border:1px solid #000;padding:6px;text-align:right;">${formatINR(it.rate)}</td>
                  <td style="border:1px solid #000;padding:6px;text-align:right;">${formatINR(it.lineTotal)}</td>
                </tr>`;
              }).join("")}
            </tbody>
          </table>
          <div class="print-total-box" style="margin-top:14px;padding:10px;border:1.5px solid #000;text-align:right;font-size:15px;font-weight:bold;">
            <div>कुल बिल (TOTAL): ${formatINR(totalPrice)}</div>
            <div style="font-size:12px;margin-top:4px;">शेष बैलेंस (BAKI): ${formatINR(remainingBaki)}</div>
          </div>
        </div>
      `;
    }

    function downloadCurrentCartBill() {
      const d = getCartDetails();
      if (d.detailed.length === 0) {
        showToast("⚠️ कृपया पहले राशन आइटम जोड़ें!");
        return;
      }
      const fin = calculateFinancials();
      const today = new Date().toISOString().split("T")[0];
      saveHTMLDownload("Ration-Bill-" + today + ".html", buildCartBillHTML(d.detailed, d.totalPrice, fin.activeRemainingBaki, today));
    }

    function checkoutAndPrintRationCart() {
      const d = getCartDetails();
      if (d.detailed.length === 0) {
        showToast("⚠️ कृपया पहले राशन आइटम जोड़ें!");
        return;
      }
      const today = new Date().toISOString().split("T")[0];
      const names = d.detailed.map(function (x) { return x.name + " (" + x.qty + ")"; }).join(", ");

      appState.expenses.unshift({
        id: "exp-" + Date.now(),
        date: today,
        spender: (appState.session && appState.session.name) || "Raja Babu",
        paidToOrPlace: "Ration Store",
        itemsPurpose: "Ration Bill (" + d.totalQty + "): " + names.slice(0, 75),
        amount: d.totalPrice
      });

      const snap = d.detailed.slice();
      appState.cart = [];
      saveState();
      closeCartDrawer();
      renderAll();

      const fin = calculateFinancials();
      triggerPrintDocument(buildCartBillHTML(snap, d.totalPrice, fin.activeRemainingBaki, today), "Ration Bill - " + today, "Ration-Bill-" + today + ".html");
    }

    function openAddRationItemModal() {
      document.getElementById("add-ration-modal").classList.remove("hidden");
    }
    function closeAddRationModal() {
      document.getElementById("add-ration-modal").classList.add("hidden");
    }
    function saveNewRationItem() {
      const name = (document.getElementById("new-shp-name").value || "").trim();
      const category = document.getElementById("new-shp-cat").value;
      const mrp = Number(document.getElementById("new-shp-mrp").value) || 100;
      const rate = Number(document.getElementById("new-shp-rate").value) || mrp;
      if (!name) {
        showToast("⚠️ कृपया आइटम का नाम लिखें!");
        return;
      }
      appState.shopItems.unshift({ id: "shp-" + Date.now(), name: name, category: category, mrp: mrp, rate: rate });
      saveState();
      closeAddRationModal();
      renderAll();
      showToast("✅ नया राशन कार्ड जुड़ गया!");
    }

    /* Search & Macro Tools */
    function handleGlobalSearch(q) {
      const term = (q || "").trim().toLowerCase();
      const sec = document.getElementById("search-results-section");
      const box = document.getElementById("search-results-container");
      const cnt = document.getElementById("search-count");
      if (!sec || !box || !cnt) return;

      renderRationCatalog();

      if (!term) {
        sec.classList.add("hidden");
        return;
      }

      const matches = [];
      appState.expenses.forEach(function (e) {
        if ((e.itemsPurpose || "").toLowerCase().includes(term) || (e.paidToOrPlace || "").toLowerCase().includes(term)) {
          matches.push({ label: "खर्च: " + e.itemsPurpose + " (" + e.paidToOrPlace + ")", val: formatINR(e.amount), tab: "expenses" });
        }
      });
      appState.loans.forEach(function (l) {
        if ((l.name || "").toLowerCase().includes(term) || (l.address || "").toLowerCase().includes(term)) {
          matches.push({ label: "लोन: " + l.name + " (" + l.address + ")", val: formatINR(getLoanMetrics(l).totalDue), tab: "loans" });
        }
      });
      (appState.insurances || []).forEach(function (p) {
        if (
          (p.companyName || "").toLowerCase().includes(term) ||
          (p.holderName || "").toLowerCase().includes(term) ||
          (p.policyNumber || "").toLowerCase().includes(term)
        ) {
          matches.push({ label: "बीमा: " + p.companyName + " — " + p.holderName, val: formatINR(getInsuranceMetrics(p).totalPolicyValue), tab: "insurance" });
        }
      });
      appState.shopItems.forEach(function (s) {
        if ((s.name || "").toLowerCase().includes(term) || (s.category || "").toLowerCase().includes(term)) {
          matches.push({ label: "राशन: " + s.name, val: formatINR(s.rate), tab: "ration" });
        }
      });

      cnt.textContent = String(matches.length);
      sec.classList.remove("hidden");

      if (matches.length === 0) {
        box.innerHTML = `<div class="text-xs text-emerald-300 py-2 text-center">कोई परिणाम नहीं मिला।</div>`;
        return;
      }

      box.innerHTML = matches.slice(0, 25).map(function (m) {
        return `
          <div onclick="switchTab('${m.tab}')" class="cursor-pointer flex items-center justify-between bg-[#042219] hover:bg-emerald-900/60 border border-emerald-800/70 rounded-xl px-3 py-2 text-xs">
            <span class="font-bold text-white truncate pr-2">${escapeHTML(m.label)}</span>
            <span class="font-black text-amber-300 shrink-0">${escapeHTML(m.val)}</span>
          </div>
        `;
      }).join("");
    }

    function applyMacro(macroTerm) {
      const inp = document.getElementById("global-search-input");
      if (inp) inp.value = macroTerm;
      handleGlobalSearch(macroTerm);
      if (macroTerm === "Loan") switchTab("loans");
      else if (macroTerm === "चावल" || macroTerm === "तेल") switchTab("ration");
      else if (macroTerm === "Shopping") switchTab("expenses");
    }

    function executeSearchJump() {
      const q = (document.getElementById("global-search-input").value || "").trim().toLowerCase();
      if (!q) {
        showToast("🔍 कृपया खोजने के लिए कुछ लिखें!");
        return;
      }
      handleGlobalSearch(q);
      if (appState.shopItems.some(function (s) { return s.name.toLowerCase().includes(q) || s.category.toLowerCase().includes(q); })) {
        switchTab("ration");
      } else if ((appState.insurances || []).some(function (p) { return (p.companyName || "").toLowerCase().includes(q) || (p.holderName || "").toLowerCase().includes(q); })) {
        switchTab("insurance");
      } else if (appState.loans.some(function (l) { return l.name.toLowerCase().includes(q); })) {
        switchTab("loans");
      } else {
        switchTab("expenses");
      }
    }

    function clearSearch() {
      const inp = document.getElementById("global-search-input");
      if (inp) inp.value = "";
      handleGlobalSearch("");
    }

    function triggerVoiceOrMacro() {
      try {
        const SpeechRec = window.SpeechRecognition || window.webkitSpeechRecognition;
        if (!SpeechRec) {
          applyMacro("चावल");
          showToast("⚡ मैक्रो फ़िल्टर सक्रिय: चावल");
          return;
        }
        const rec = new SpeechRec();
        rec.lang = "hi-IN";
        rec.onresult = function (ev) {
          const spoken = ev.results[0][0].transcript || "";
          document.getElementById("global-search-input").value = spoken;
          handleGlobalSearch(spoken);
        };
        rec.start();
      } catch (e) {
        applyMacro("चावल");
      }
    }

    /* Profile Modal & VIP Backpack */
    function openProfileModal() {
      const fin = calculateFinancials();
      const sess = appState.session || INITIAL_DATA.session;
      document.getElementById("profile-name-display").textContent = sess.playerTag || sess.name || "Player904730";
      document.getElementById("profile-uid-display").textContent = sess.uid || "36904730";
      document.getElementById("profile-phone-display").textContent = sess.mobile ? "+91 " + sess.mobile : "Bind Phone";
      document.getElementById("profile-baki-display").textContent = formatINR(fin.activeRemainingBaki);

      const grid = document.getElementById("backpack-vip-grid");
      const vipLevels = [
        { lv: 1, icon: "🔰", label: "VIP 1" },
        { lv: 2, icon: "💎", label: "VIP 2" },
        { lv: 3, icon: "👑", label: "VIP 3" },
        { lv: 4, icon: "🏆", label: "VIP 4" },
        { lv: 5, icon: "🛡️", label: "VIP 5" },
        { lv: 6, icon: "⚡", label: "VIP 6" },
        { lv: 7, icon: "🌟", label: "VIP 7" },
        { lv: 8, icon: "🔥", label: "VIP 8" }
      ];
      grid.innerHTML = vipLevels.map(function (v) {
        return `
          <div onclick="showToast('${v.label} — Raja Babu Digital Khata')" class="cursor-pointer bg-emerald-950/90 border border-[#d4af37]/40 rounded-xl p-1.5 flex flex-col items-center">
            <span class="text-base">${v.icon}</span>
            <span class="text-[9px] font-extrabold text-amber-200 mt-0.5">${v.label}</span>
          </div>
        `;
      }).join("");

      document.getElementById("profile-modal").classList.remove("hidden");
    }

    function closeProfileModal() {
      document.getElementById("profile-modal").classList.add("hidden");
    }

    function editProfileName() {
      const current = appState.session.name || "Raja Babu";
      const updated = prompt("अपना नया नाम लिखें:", current);
      if (updated && updated.trim()) {
        appState.session.name = updated.trim();
        appState.session.playerTag = updated.trim();
        const accIdx = appState.accounts.findIndex(function (a) { return a.mobile === appState.session.mobile; });
        if (accIdx !== -1) {
          appState.accounts[accIdx].name = updated.trim();
          appState.accounts[accIdx].playerTag = updated.trim();
        }
        saveState();
        renderAll();
        openProfileModal();
        showToast("✅ नाम अपडेट हो गया!");
      }
    }

    function copyUID() {
      const uid = appState.session.uid || "36904730";
      try {
        const ta = document.createElement("textarea");
        ta.value = uid;
        document.body.appendChild(ta);
        ta.select();
        document.execCommand("copy");
        document.body.removeChild(ta);
        showToast("📋 UID कॉपी हो गया: " + uid);
      } catch (e) {
        showToast("UID: " + uid);
      }
    }

    function bindPhoneQuick() {
      const current = appState.session.mobile || "";
      const mob = prompt("10 अंकों का मोबाइल नंबर दर्ज करें:", current);
      if (mob && /^\d{10}$/.test(mob.trim())) {
        appState.session.mobile = mob.trim();
        saveState();
        openProfileModal();
        showToast("📱 मोबाइल नंबर लिंक हो गया!");
      } else if (mob !== null) {
        showToast("⚠️ कृपया सही 10 अंकों का मोबाइल नंबर दर्ज करें!");
      }
    }

    function updateProfilePhoto(event) {
      const file = event.target.files && event.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = function (e) {
        appState.session.photo = e.target.result;
        const accIdx = appState.accounts.findIndex(function (a) { return a.mobile === appState.session.mobile; });
        if (accIdx !== -1) appState.accounts[accIdx].photo = e.target.result;
        saveState();
        renderAll();
        openProfileModal();
        showToast("📷 प्रोफ़ाइल फोटो सेव हो गई!");
      };
      reader.readAsDataURL(file);
    }

    /* Camera Capture */
    function openCameraModal(mode, itemId) {
      cameraTargetMode = mode || "search";
      cameraTargetItemId = itemId || null;
      document.getElementById("camera-video").classList.add("hidden");
      document.getElementById("camera-preview").classList.add("hidden");
      document.getElementById("camera-placeholder").classList.remove("hidden");
      document.getElementById("camera-modal").classList.remove("hidden");
    }

    function closeCameraModal() {
      stopDeviceCamera();
      document.getElementById("camera-modal").classList.add("hidden");
    }

    function startDeviceCamera() {
      if (!navigator.mediaDevices || !navigator.mediaDevices.getUserMedia) {
        showToast("ℹ️ कृपया 'गैलरी' बटन से फ़ोटो चुनें।");
        return;
      }
      navigator.mediaDevices.getUserMedia({ video: { facingMode: "environment" } })
        .then(function (stream) {
          activeMediaStream = stream;
          const vid = document.getElementById("camera-video");
          vid.srcObject = stream;
          vid.classList.remove("hidden");
          document.getElementById("camera-placeholder").classList.add("hidden");
        })
        .catch(function () {
          showToast("ℹ️ कैमरा अनुमति नहीं मिली, 'गैलरी' से फ़ोटो चुनें।");
        });
    }

    function stopDeviceCamera() {
      if (activeMediaStream) {
        activeMediaStream.getTracks().forEach(function (t) { t.stop(); });
        activeMediaStream = null;
      }
    }

    function captureCameraFrame() {
      const vid = document.getElementById("camera-video");
      if (!vid || vid.classList.contains("hidden")) {
        showToast("⚠️ पहले 'कैमरा ऑन' दबाएं या 'गैलरी' चुनें।");
        return;
      }
      const c = document.createElement("canvas");
      c.width = vid.videoWidth || 320;
      c.height = vid.videoHeight || 240;
      c.getContext("2d").drawImage(vid, 0, 0, c.width, c.height);
      applyCapturedPhotoDataURL(c.toDataURL("image/jpeg", 0.85));
    }

    function handleCameraFileUpload(event) {
      const file = event.target.files && event.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = function (e) {
        applyCapturedPhotoDataURL(e.target.result);
      };
      reader.readAsDataURL(file);
    }

    function applyCapturedPhotoDataURL(dataUrl) {
      const prev = document.getElementById("camera-preview");
      prev.src = dataUrl;
      prev.classList.remove("hidden");
      document.getElementById("camera-placeholder").classList.add("hidden");
      if (cameraTargetMode === "ration" && cameraTargetItemId) {
        const it = appState.shopItems.find(function (s) { return s.id === cameraTargetItemId; });
        if (it) {
          it.customPhoto = dataUrl;
          saveState();
          renderRationCatalog();
          showToast("📷 कार्ड फ़ोटो सेव हो गई!");
        }
      } else {
        appState.session.photo = dataUrl;
        saveState();
        renderAll();
        showToast("📷 फ़ोटो सेव हो गई!");
      }
      setTimeout(closeCameraModal, 500);
    }

    /* Single Loan Profile Print & Download */
    function buildSingleLoanHTML(ln) {
      const m = getLoanMetrics(ln);
      const today = new Date().toISOString().split("T")[0];
      return `
        <div style="width:100%;max-width:100%;box-sizing:border-box;border:2px solid #000;padding:16px;font-family:sans-serif;color:#000;background:#fff;">
          <h2 style="text-align:center;margin:0;font-size:18px;">RAJA BABU DIGITAL KHATA — LOAN STATEMENT</h2>
          <p style="text-align:center;margin:4px 0 12px;font-size:12px;">Date: ${today} | Borrower: <b>${escapeHTML(ln.name)}</b> | Mobile: ${escapeHTML(ln.mobile)}</p>
          <p style="font-size:12px;margin:4px 0;">पता: ${escapeHTML(ln.address)} | प्रकार: ${escapeHTML(ln.loanType)} | ब्याज दर: ${ln.interestRate}%</p>
          <table style="width:100%;border-collapse:collapse;font-size:12px;margin-top:8px;">
            <thead>
              <tr style="background:#eee;">
                <th style="border:1px solid #000;padding:6px;text-align:left;">तारीख</th>
                <th style="border:1px solid #000;padding:6px;text-align:left;">विवरण</th>
                <th style="border:1px solid #000;padding:6px;text-align:right;">राशि</th>
              </tr>
            </thead>
            <tbody>
              ${(ln.history || []).map(function (h) {
                return `<tr>
                  <td style="border:1px solid #000;padding:6px;">${escapeHTML(h.date)}</td>
                  <td style="border:1px solid #000;padding:6px;">${escapeHTML(h.type)}</td>
                  <td style="border:1px solid #000;padding:6px;text-align:right;">${formatINR(h.amount)}</td>
                </tr>`;
              }).join("")}
            </tbody>
          </table>
          <div class="print-total-box" style="margin-top:14px;padding:10px;border:1.5px solid #000;text-align:right;font-size:14px;font-weight:bold;">
            मूलधन: ${formatINR(m.principal)} | ब्याज जुड़ा: ${formatINR(m.interestAdded)} | मूलधन जमा: ${formatINR(m.jamaPaid)} | शेष बकाया: ${formatINR(m.totalDue)}
          </div>
        </div>
      `;
    }

    function printSingleLoanProfile(loanId) {
      const ln = appState.loans.find(function (l) { return l.id === loanId; });
      if (!ln) return;
      const safeName = (ln.name || "Loan").replace(/[^a-zA-Z0-9_-]/g, "_");
      triggerPrintDocument(buildSingleLoanHTML(ln), "Loan Statement - " + ln.name, "Loan-" + safeName + ".html");
    }

    function downloadSingleLoanProfile(loanId) {
      const ln = appState.loans.find(function (l) { return l.id === loanId; });
      if (!ln) return;
      const safeName = (ln.name || "Loan").replace(/[^a-zA-Z0-9_-]/g, "_");
      saveHTMLDownload("Loan-" + safeName + ".html", buildSingleLoanHTML(ln));
    }

    /* Full-Scale Print Out & Download Engine (Zero Clipping) */
    function buildFullReportHTML(mode) {
      const fin = calculateFinancials();
      const today = new Date().toISOString().split("T")[0];
      const holder = (appState.session && appState.session.name) || "Raja Babu";
      let bodySections = "";

      if (mode === "all" || mode === "income") {
        bodySections += `
          <h3 style="margin:14px 0 6px;font-size:15px;">1. PF एवं Government खाता (PF: ${formatINR(fin.pfPool)} | Govt: ${formatINR(fin.govPool)})</h3>
          <table style="width:100%;border-collapse:collapse;font-size:12px;">
            <thead>
              <tr style="background:#eee;">
                <th style="border:1px solid #000;padding:6px;text-align:left;">तारीख</th>
                <th style="border:1px solid #000;padding:6px;text-align:left;">खाता</th>
                <th style="border:1px solid #000;padding:6px;text-align:left;">कंपनी / विभाग</th>
                <th style="border:1px solid #000;padding:6px;text-align:right;">सैलरी / आय</th>
                <th style="border:1px solid #000;padding:6px;text-align:right;">PF / अतिरिक्त</th>
              </tr>
            </thead>
            <tbody>
              ${appState.incomes.map(function (i) {
                return `<tr>
                  <td style="border:1px solid #000;padding:6px;">${escapeHTML(i.date)}</td>
                  <td style="border:1px solid #000;padding:6px;">${escapeHTML(getAccountLabel(i.accountType))}</td>
                  <td style="border:1px solid #000;padding:6px;word-break:break-word;">${escapeHTML(i.companyName)} (${escapeHTML(i.personName)})</td>
                  <td style="border:1px solid #000;padding:6px;text-align:right;">${formatINR(i.salary)}</td>
                  <td style="border:1px solid #000;padding:6px;text-align:right;">${formatINR(i.pfAmount)}</td>
                </tr>`;
              }).join("")}
            </tbody>
          </table>
        `;
      }

      if (mode === "all" || mode === "expenses") {
        bodySections += `
          <h3 style="margin:14px 0 6px;font-size:15px;">2. दैनिक खर्च विवरण (कुल खर्च: ${formatINR(fin.totalExpenses)})</h3>
          <table style="width:100%;border-collapse:collapse;font-size:12px;">
            <thead>
              <tr style="background:#eee;">
                <th style="border:1px solid #000;padding:6px;text-align:left;">तारीख</th>
                <th style="border:1px solid #000;padding:6px;text-align:left;">विवरण / किसको</th>
                <th style="border:1px solid #000;padding:6px;text-align:right;">राशि</th>
              </tr>
            </thead>
            <tbody>
              ${appState.expenses.map(function (e) {
                return `<tr>
                  <td style="border:1px solid #000;padding:6px;">${escapeHTML(e.date)}</td>
                  <td style="border:1px solid #000;padding:6px;word-break:break-word;">${escapeHTML(e.itemsPurpose)} (${escapeHTML(e.paidToOrPlace)})</td>
                  <td style="border:1px solid #000;padding:6px;text-align:right;">${formatINR(e.amount)}</td>
                </tr>`;
              }).join("")}
            </tbody>
          </table>
        `;
      }

      if (mode === "all" || mode === "loans") {
        bodySections += `
          <h3 style="margin:14px 0 6px;font-size:15px;">3. उधार / लोन खाता विवरण (कुल मूलधन: ${formatINR(fin.totalLoanPrincipal)})</h3>
          <table style="width:100%;border-collapse:collapse;font-size:12px;">
            <thead>
              <tr style="background:#eee;">
                <th style="border:1px solid #000;padding:6px;text-align:left;">नाम</th>
                <th style="border:1px solid #000;padding:6px;text-align:left;">प्रकार / पता</th>
                <th style="border:1px solid #000;padding:6px;text-align:right;">मूलधन</th>
                <th style="border:1px solid #000;padding:6px;text-align:right;">शेष बकाया</th>
              </tr>
            </thead>
            <tbody>
              ${appState.loans.map(function (l) {
                const m = getLoanMetrics(l);
                return `<tr>
                  <td style="border:1px solid #000;padding:6px;">${escapeHTML(l.name)}</td>
                  <td style="border:1px solid #000;padding:6px;word-break:break-word;">${escapeHTML(l.loanType)} • ${escapeHTML(l.address)}</td>
                  <td style="border:1px solid #000;padding:6px;text-align:right;">${formatINR(m.principal)}</td>
                  <td style="border:1px solid #000;padding:6px;text-align:right;">${formatINR(m.totalDue)}</td>
                </tr>`;
              }).join("")}
            </tbody>
          </table>
        `;
      }

      if (mode === "all" || mode === "insurance") {
        bodySections += `
          <h3 style="margin:14px 0 6px;font-size:15px;">4. बीमा पॉलिसी विवरण (कुल बीमा + ब्याज: ${formatINR(fin.totalInsuranceAmount)})</h3>
          <table style="width:100%;border-collapse:collapse;font-size:12px;">
            <thead>
              <tr style="background:#eee;">
                <th style="border:1px solid #000;padding:6px;text-align:left;">कंपनी व पॉलिसी</th>
                <th style="border:1px solid #000;padding:6px;text-align:left;">बीमाधारक व पता</th>
                <th style="border:1px solid #000;padding:6px;text-align:right;">मूल + ब्याज</th>
                <th style="border:1px solid #000;padding:6px;text-align:right;">जमा EMI</th>
              </tr>
            </thead>
            <tbody>
              ${(appState.insurances || []).map(function (p) {
                const m = getInsuranceMetrics(p);
                return `<tr>
                  <td style="border:1px solid #000;padding:6px;word-break:break-word;">${escapeHTML(p.companyName)} (${escapeHTML(p.policyNumber)})</td>
                  <td style="border:1px solid #000;padding:6px;word-break:break-word;">${escapeHTML(p.holderName)} • ${escapeHTML(p.holderMobile)} • ${escapeHTML(p.holderAddress)}</td>
                  <td style="border:1px solid #000;padding:6px;text-align:right;">${formatINR(m.baseAmount)} + ${formatINR(m.interestAmount)}</td>
                  <td style="border:1px solid #000;padding:6px;text-align:right;">${formatINR(m.emiPaid)}</td>
                </tr>`;
              }).join("")}
            </tbody>
          </table>
        `;
      }

      if (mode === "ration") {
        bodySections += `
          <h3 style="margin:14px 0 6px;font-size:15px;">राशन व रेट कैटलॉग (${appState.shopItems.length} आइटम)</h3>
          <table style="width:100%;border-collapse:collapse;font-size:11px;">
            <thead>
              <tr style="background:#eee;">
                <th style="border:1px solid #000;padding:5px;text-align:left;">#</th>
                <th style="border:1px solid #000;padding:5px;text-align:left;">आइटम का नाम</th>
                <th style="border:1px solid #000;padding:5px;text-align:left;">श्रेणी</th>
                <th style="border:1px solid #000;padding:5px;text-align:right;">MRP</th>
                <th style="border:1px solid #000;padding:5px;text-align:right;">रेट</th>
              </tr>
            </thead>
            <tbody>
              ${appState.shopItems.map(function (s, idx) {
                return `<tr>
                  <td style="border:1px solid #000;padding:5px;">${idx + 1}</td>
                  <td style="border:1px solid #000;padding:5px;word-break:break-word;">${escapeHTML(s.name)}</td>
                  <td style="border:1px solid #000;padding:5px;">${escapeHTML(s.category)}</td>
                  <td style="border:1px solid #000;padding:5px;text-align:right;">${formatINR(s.mrp)}</td>
                  <td style="border:1px solid #000;padding:5px;text-align:right;">${formatINR(s.rate)}</td>
                </tr>`;
              }).join("")}
            </tbody>
          </table>
        `;
      }

      return `
        <div style="width:100%;max-width:100%;box-sizing:border-box;font-family:sans-serif;color:#000;background:#fff;">
          <h2 style="text-align:center;margin:0;font-size:19px;">RAJA BABU DIGITAL KHATA — REPORT</h2>
          <p style="text-align:center;margin:4px 0 12px;font-size:12px;">दिनांक: ${today} | खाताधारक: ${escapeHTML(holder)} | स्थायी कटौती खाता: <b>${escapeHTML(getAccountLabel(fin.activeDeductionAccount))}</b></p>
          <div class="print-total-box" style="padding:8px 10px;border:1.5px solid #000;font-size:12px;font-weight:bold;margin-bottom:10px;">
            PF पूल: ${formatINR(fin.pfPool)} | Govt पूल: ${formatINR(fin.govPool)} | कुल खर्च: ${formatINR(fin.totalExpenses)} | चयनित शेष: ${formatINR(fin.activeRemainingBaki)}
          </div>
          ${bodySections}
        </div>
      `;
    }

    function openPrintReport(mode) {
      const label = mode || "all";
      const html = buildFullReportHTML(label);
      triggerPrintDocument(html, "Raja Babu Report (" + label + ")", "Raja-Babu-" + label + "-Report.html");
    }

    function downloadReportFile(mode) {
      const label = mode || "all";
      saveHTMLDownload("Raja-Babu-" + label + "-Report.html", buildFullReportHTML(label));
    }

    function triggerPrintDocument(innerHTML, titleText, filename) {
      lastPreviewHTML = innerHTML;
      lastPreviewFilename = filename || "Raja-Babu-Report.html";

      const printArea = document.getElementById("print-area");
      const previewModal = document.getElementById("print-preview-modal");
      const previewTitle = document.getElementById("print-preview-title");
      const previewBody = document.getElementById("print-preview-body");

      if (printArea) {
        printArea.innerHTML = innerHTML;
        printArea.classList.remove("hidden");
      }
      if (previewTitle) previewTitle.textContent = "🖨️ " + (titleText || "प्रिंट व डाउनलोड प्रीव्यू");
      if (previewBody) previewBody.innerHTML = innerHTML;
      if (previewModal) previewModal.classList.remove("hidden");

      setTimeout(function () {
        try {
          window.print();
        } catch (e) {}
      }, 120);
    }

    function executeNativeWindowPrint() {
      const printArea = document.getElementById("print-area");
      if (printArea && lastPreviewHTML) {
        printArea.innerHTML = lastPreviewHTML;
        printArea.classList.remove("hidden");
      }
      try {
        window.print();
      } catch (e) {}
    }

    function closePrintPreviewModal() {
      const previewModal = document.getElementById("print-preview-modal");
      const printArea = document.getElementById("print-area");
      if (previewModal) previewModal.classList.add("hidden");
      if (printArea) printArea.classList.add("hidden");
    }

    function downloadCurrentPreviewHTML() {
      const htmlContent = lastPreviewHTML || buildFullReportHTML("all");
      saveHTMLDownload(lastPreviewFilename || "Raja-Babu-Report.html", htmlContent);
    }

    function saveHTMLDownload(filename, bodyInnerHTML) {
      try {
        const fullDoc = `<!DOCTYPE html><html lang="hi"><head><meta charset="UTF-8"><title>${escapeHTML(filename)}</title><style>@page{size:A4 portrait;margin:10mm;}body{font-family:sans-serif;color:#000;background:#fff;margin:0;padding:12px;}table{width:100%;border-collapse:collapse;}th,td{border:1px solid #000;padding:6px;}</style></head><body>${bodyInnerHTML}</body></html>`;
        const blob = new Blob([fullDoc], { type: "text/html;charset=utf-8" });
        const url = URL.createObjectURL(blob);
        const a = document.createElement("a");
        a.href = url;
        a.download = filename;
        document.body.appendChild(a);
        a.click();
        document.body.removeChild(a);
        setTimeout(function () { URL.revokeObjectURL(url); }, 1000);
        showToast("📥 फ़ाइल डाउनलोड हो गई: " + filename);
      } catch (e) {
        showToast("⚠️ डाउनलोड में समस्या आई।");
      }
    }

    /* JSON Backup & Restore */
    function downloadJSONBackup() {
      const dataStr = JSON.stringify(appState, null, 2);
      const blob = new Blob([dataStr], { type: "application/json" });
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = "Raja-Babu-Smart-Khata-Backup.json";
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      setTimeout(function () { URL.revokeObjectURL(url); }, 1000);
      showToast("⬇️ JSON बैकअप डाउनलोड हो गया!");
    }

    function uploadJSONBackup(event) {
      const file = event.target.files && event.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = function (e) {
        try {
          const parsed = JSON.parse(e.target.result);
          if (parsed && typeof parsed === "object") {
            appState = { ...JSON.parse(JSON.stringify(INITIAL_DATA)), ...parsed };
            saveState();
            enforceAuthGate();
            renderAll();
            showToast("✅ JSON डेटा सफलतापूर्वक रिस्टोर हो गया!");
          }
        } catch (err) {
          showToast("❌ अमान्य JSON फ़ाइल!");
        }
      };
      reader.readAsText(file);
    }

    function resetToOriginalJSON() {
      const preservedAccounts = Array.isArray(appState.accounts) ? appState.accounts.slice() : [];
      appState = JSON.parse(JSON.stringify(INITIAL_DATA));
      appState.accounts = preservedAccounts;
      appState.session.isAuthenticated = false;
      saveState();
      enforceAuthGate();
      renderAll();
      showToast("🔄 मूल JSON डेटा रीसेट हो गया! (नया Login करें)");
    }

    /* Immediate, Fault-Tolerant Initialization */
    (function bootstrapApp() {
      try {
        appState = safeLoadState();
        renderAll();
        startQuickSplash();
      } catch (e) {
        appState = JSON.parse(JSON.stringify(INITIAL_DATA));
        try {
          renderAll();
          enforceAuthGate();
        } catch (err2) {}
      }
    })();

    window.addEventListener("load", function () {
      try {
        if (window.speechSynthesis && typeof window.speechSynthesis.getVoices === "function") {
          window.speechSynthesis.getVoices();
        }
        if (!splashDismissed && splashSecondsElapsed < 0.2) {
          startQuickSplash();
        }
      } catch (e) {}
    });
  </script>
</body>
</html>
```
