```html
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Petualangan Transformasi & Translasi Fungsi</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Plus Jakarta Sans & JetBrains Mono -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@500;700&family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <style>
    body {
      font-family: 'Plus Jakarta Sans', sans-serif;
      background: linear-gradient(135deg, #eff6ff 0%, #f0fdf4 50%, #fefce8 100%);
      min-height: 100vh;
    }
    .font-mono-math {
      font-family: 'JetBrains Mono', monospace;
    }
    /* Custom Range Slider Styling */
    input[type="range"] {
      -webkit-appearance: none;
      appearance: none;
      height: 8px;
      border-radius: 999px;
      background: #cbd5e1;
      outline: none;
    }
    input[type="range"]::-webkit-slider-thumb {
      -webkit-appearance: none;
      appearance: none;
      width: 22px;
      height: 22px;
      border-radius: 50%;
      background: #2563eb;
      cursor: pointer;
      border: 3px solid #ffffff;
      box-shadow: 0 2px 6px rgba(37, 99, 235, 0.4);
      transition: transform 0.15s ease;
    }
    input[type="range"]::-webkit-slider-thumb:hover {
      transform: scale(1.15);
    }
    input[type="range"].slider-b::-webkit-slider-thumb {
      background: #059669;
      box-shadow: 0 2px 6px rgba(5, 150, 105, 0.4);
    }
    /* Floating & Pulse Animations */
    @keyframes floatSlow {
      0%, 100% { transform: translateY(0px); }
      50% { transform: translateY(-6px); }
    }
    .animate-float {
      animation: floatSlow 3s ease-in-out infinite;
    }
    .tab-btn-active {
      background: linear-gradient(135deg, #2563eb 0%, #1d4ed8 100%);
      color: #ffffff;
      box-shadow: 0 8px 20px -4px rgba(37, 99, 235, 0.45);
      transform: translateY(-2px);
    }
    .card-adventure {
      background: rgba(255, 255, 255, 0.94);
      backdrop-filter: blur(10px);
      border: 1px solid rgba(226, 232, 240, 0.9);
      box-shadow: 0 10px 25px -5px rgba(15, 23, 42, 0.06);
    }
    canvas {
      touch-action: none;
      display: block;
    }
  </style>
</head>
<body class="text-slate-800 antialiased selection:bg-blue-200 selection:text-blue-900">

  <!-- Top Navigation Header -->
  <header class="sticky top-0 z-30 bg-white/90 backdrop-blur-md border-b border-slate-200 shadow-sm">
    <div class="max-w-6xl mx-auto px-4 py-3 flex flex-wrap items-center justify-between gap-3">
      <div class="flex items-center gap-3">
        <div class="w-11 h-11 rounded-2xl bg-gradient-to-br from-blue-600 to-indigo-600 flex items-center justify-center text-white shadow-md animate-float">
          <!-- Drone / Compass SVG Icon -->
          <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M12 2L14.5 9.5L22 12L14.5 14.5L12 22L9.5 14.5L2 12L9.5 9.5L12 2Z" />
          </svg>
        </div>
        <div>
          <span class="inline-block text-[11px] font-bold uppercase tracking-wider px-2.5 py-0.5 rounded-full bg-blue-100 text-blue-700">
            Gim Edukasi Matematika • Kelas XI
          </span>
          <h1 class="text-base sm:text-xl font-extrabold text-slate-900 leading-tight">
            Petualangan Transformasi & Translasi Fungsi
          </h1>
        </div>
      </div>

      <!-- Progress XP Badge -->
      <div class="flex items-center gap-3 bg-slate-100 px-3.5 py-2 rounded-2xl border border-slate-200">
        <div class="text-right">
          <div class="text-[11px] font-semibold text-slate-500">Poin Petualang</div>
          <div class="text-sm font-extrabold text-amber-600" id="xp-display">0 / 100 XP</div>
        </div>
        <div class="w-9 h-9 rounded-xl bg-amber-100 text-amber-600 flex items-center justify-center font-bold text-lg">
          ★
        </div>
      </div>
    </div>

    <!-- Step Navigation Tabs -->
    <div class="max-w-6xl mx-auto px-4 pb-3 pt-1 overflow-x-auto">
      <nav class="flex items-center gap-2 min-w-max" aria-label="Tahapan Petualangan">
        <button onclick="switchTab(0)" id="tab-btn-0" class="tab-btn-active flex items-center gap-2 px-4 py-2.5 rounded-2xl text-xs sm:text-sm font-bold transition-all cursor-pointer">
          <span class="w-6 h-6 rounded-full bg-white/20 flex items-center justify-center text-xs">1</span>
          <span>Tujuan & Peta Misi</span>
        </button>
        <button onclick="switchTab(1)" id="tab-btn-1" class="bg-white hover:bg-slate-100 text-slate-700 border border-slate-200 flex items-center gap-2 px-4 py-2.5 rounded-2xl text-xs sm:text-sm font-bold transition-all cursor-pointer">
          <span class="w-6 h-6 rounded-full bg-blue-100 text-blue-700 flex items-center justify-center text-xs">2</span>
          <span>Simulasi Animasi Bergerak</span>
        </button>
        <button onclick="switchTab(2)" id="tab-btn-2" class="bg-white hover:bg-slate-100 text-slate-700 border border-slate-200 flex items-center gap-2 px-4 py-2.5 rounded-2xl text-xs sm:text-sm font-bold transition-all cursor-pointer">
          <span class="w-6 h-6 rounded-full bg-emerald-100 text-emerald-700 flex items-center justify-center text-xs">3</span>
          <span>Tantangan & Contoh Soal</span>
        </button>
        <button onclick="switchTab(3)" id="tab-btn-3" class="bg-white hover:bg-slate-100 text-slate-700 border border-slate-200 flex items-center gap-2 px-4 py-2.5 rounded-2xl text-xs sm:text-sm font-bold transition-all cursor-pointer">
          <span class="w-6 h-6 rounded-full bg-purple-100 text-purple-700 flex items-center justify-center text-xs">4</span>
          <span>Refleksi & Sertifikat</span>
        </button>
      </nav>
    </div>
  </header>

  <!-- Main Content Container -->
  <main class="max-w-6xl mx-auto px-4 py-6 sm:py-8">

    <!-- ==================== TAB 0: TUJUAN PEMBELAJARAN ==================== -->
    <section id="tab-panel-0" class="space-y-6">
      <!-- Hero Story Banner -->
      <div class="card-adventure rounded-3xl p-6 sm:p-8 bg-gradient-to-r from-blue-600 via-indigo-600 to-violet-600 text-white relative overflow-hidden">
        <div class="relative z-10 max-w-3xl space-y-3">
          <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-white/20 text-xs font-bold tracking-wide">
            <span>MISI NAVIGASI KOORDINAT</span>
          </div>
          <h2 class="text-2xl sm:text-3xl font-extrabold leading-snug">
            Selamat Datang, Kapten Navigator! 🚀
          </h2>
          <p class="text-blue-100 text-sm sm:text-base leading-relaxed">
            Dalam petualangan kali ini, kamu bertugas memandu <strong>Drone Penjelajah</strong> melintasi lembah koordinat Kartesius. Angin lintang dan perubahan ketinggian akan menggeser (<strong>translasi</strong>) maupun memantulkan (<strong>refleksi</strong>) jalur terbang fungsi kita. Mari kuasai rumusnya sebelum memulai simulasi!
          </p>
          <div class="pt-2">
            <button onclick="switchTab(1); addXP(20, 'Membaca Misi Awal')" class="inline-flex items-center gap-2 bg-amber-400 hover:bg-amber-300 text-slate-950 font-extrabold px-5 py-3 rounded-2xl shadow-lg transition transform hover:scale-105 cursor-pointer text-sm">
              <span>Mulai Eksplorasi Animasi</span>
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M13 7l5 5m0 0l-5 5m5-5H6" />
              </svg>
            </button>
          </div>
        </div>
        <!-- Decorative SVG Circles -->
        <div class="hidden md:block absolute -right-10 -bottom-10 w-64 h-64 rounded-full bg-white/10"></div>
        <div class="hidden md:block absolute right-16 top-6 w-24 h-24 rounded-full bg-amber-300/20"></div>
      </div>

      <!-- 3 Learning Objectives Cards -->
      <div>
        <h3 class="text-lg sm:text-xl font-extrabold text-slate-900 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 rounded-xl bg-blue-600 text-white flex items-center justify-center text-sm">🎯</span>
          <span>Tujuan Pembelajaran</span>
        </h3>
        <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
          <!-- Card 1 -->
          <div class="card-adventure rounded-3xl p-5 border-t-4 border-t-blue-500 hover:shadow-lg transition">
            <div class="w-12 h-12 rounded-2xl bg-blue-100 text-blue-600 flex items-center justify-center font-extrabold text-xl mb-3">
              01
            </div>
            <h4 class="font-extrabold text-base text-slate-900 mb-1.5">Konsep Transformasi Fungsi</h4>
            <p class="text-sm text-slate-600 leading-relaxed">
              Memahami bagaimana perubahan parameter pada persamaan fungsi <span class="font-mono-math font-bold text-blue-700">y = f(x)</span> mengubah posisi atau orientasi grafik pada bidang Kartesius tanpa mengubah bentuk dasarnya.
            </p>
          </div>
          <!-- Card 2 -->
          <div class="card-adventure rounded-3xl p-5 border-t-4 border-t-emerald-500 hover:shadow-lg transition">
            <div class="w-12 h-12 rounded-2xl bg-emerald-100 text-emerald-600 flex items-center justify-center font-extrabold text-xl mb-3">
              02
            </div>
            <h4 class="font-extrabold text-base text-slate-900 mb-1.5">Translasi Horizontal & Vertikal</h4>
            <p class="text-sm text-slate-600 leading-relaxed">
              Menentukan persamaan bayangan fungsi hasil pergeseran vektor <span class="font-mono-math font-bold text-emerald-700">T = (a, b)</span> menjadi <span class="font-mono-math font-bold text-emerald-700">y = f(x - a) + b</span> melalui simulasi animasi bergerak.
            </p>
          </div>
          <!-- Card 3 -->
          <div class="card-adventure rounded-3xl p-5 border-t-4 border-t-purple-500 hover:shadow-lg transition">
            <div class="w-12 h-12 rounded-2xl bg-purple-100 text-purple-600 flex items-center justify-center font-extrabold text-xl mb-3">
              03
            </div>
            <h4 class="font-extrabold text-base text-slate-900 mb-1.5">Perbandingan Refleksi & Aplikasi</h4>
            <p class="text-sm text-slate-600 leading-relaxed">
              Membedakan sifat pergeseran (translasi) dengan pencerminan (refleksi) terhadap sumbu koordinat serta menyelesaikan tantangan kontekstual.
            </p>
          </div>
        </div>
      </div>

      <!-- Quick Concept Summary Box -->
      <div class="card-adventure rounded-3xl p-6">
        <h3 class="text-lg font-extrabold text-slate-900 mb-4 flex items-center gap-2">
          <span class="w-8 h-8 rounded-xl bg-amber-500 text-white flex items-center justify-center text-sm">📘</span>
          <span>Peta Konsep Cepat (Bekal Petualangan)</span>
        </h3>
        <div class="grid grid-cols-1 md:grid-cols-2 gap-5">
          <div class="bg-blue-50/80 border border-blue-200 rounded-2xl p-4 space-y-2">
            <div class="flex items-center justify-between">
              <span class="font-extrabold text-blue-900">1. Translasi Fungsi (Pergeseran)</span>
              <span class="font-mono-math text-xs font-bold bg-blue-600 text-white px-2.5 py-1 rounded-lg">y = f(x - a) + b</span>
            </div>
            <ul class="text-xs sm:text-sm text-slate-700 space-y-1.5 list-disc list-inside">
              <li><strong>Geser Kanan (<span class="font-mono-math">a &gt; 0</span>):</strong> substitusi <span class="font-mono-math text-blue-700">x</span> dengan <span class="font-mono-math text-blue-700">(x - a)</span>.</li>
              <li><strong>Geser Kiri (<span class="font-mono-math">a &lt; 0</span>):</strong> substitusi <span class="font-mono-math text-blue-700">x</span> dengan <span class="font-mono-math text-blue-700">(x + |a|)</span>.</li>
              <li><strong>Geser Atas (<span class="font-mono-math">b &gt; 0</span>):</strong> tambahkan <span class="font-mono-math text-emerald-700">+ b</span> di luar fungsi.</li>
              <li><strong>Geser Bawah (<span class="font-mono-math">b &lt; 0</span>):</strong> kurangkan <span class="font-mono-math text-emerald-700">- |b|</span> di luar fungsi.</li>
            </ul>
          </div>

          <div class="bg-purple-50/80 border border-purple-200 rounded-2xl p-4 space-y-2">
            <div class="flex items-center justify-between">
              <span class="font-extrabold text-purple-900">2. Perbandingan: Refleksi (Pencerminan)</span>
              <span class="font-mono-math text-xs font-bold bg-purple-600 text-white px-2.5 py-1 rounded-lg">Cermin Sumbu</span>
            </div>
            <ul class="text-xs sm:text-sm text-slate-700 space-y-1.5 list-disc list-inside">
              <li><strong>Refleksi Sumbu-X:</strong> <span class="font-mono-math text-purple-700">y = -f(x)</span> (kurva terbalik atas-bawah).</li>
              <li><strong>Refleksi Sumbu-Y:</strong> <span class="font-mono-math text-purple-700">y = f(-x)</span> (kurva terbalik kiri-kanan).</li>
              <li><strong>Bedanya:</strong> Translasi <em>menggeser</em> tanpa membalik bentuk, sedangkan refleksi <em>membalikkan</em> arah hadap kurva seperti bercermin.</li>
            </ul>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== TAB 1: SIMULASI ANIMASI BERGERAK ==================== -->
    <section id="tab-panel-1" class="hidden space-y-6">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">
        
        <!-- Left Control Panel (5 cols) -->
        <div class="lg:col-span-5 card-adventure rounded-3xl p-5 sm:p-6 space-y-5">
          <div>
            <span class="text-xs font-bold uppercase tracking-wider text-blue-600">Laboratorium Gerak</span>
            <h2 class="text-xl font-extrabold text-slate-900">Kendali Transformasi Fungsi</h2>
            <p class="text-xs text-slate-500 mt-1">Atur jenis fungsi, vektor geser, atau mode refleksi lalu jalankan animasinya!</p>
          </div>

          <!-- Step 1: Base Function Selector -->
          <div class="space-y-2">
            <label class="block text-xs font-bold uppercase tracking-wide text-slate-600">1. Pilih Fungsi Asal f(x)</label>
            <div class="grid grid-cols-3 gap-2">
              <button onclick="setBaseFunc('quad')" id="func-btn-quad" class="py-2.5 px-3 rounded-xl font-mono-math text-xs sm:text-sm font-bold bg-blue-600 text-white shadow transition cursor-pointer">
                f(x) = x²
              </button>
              <button onclick="setBaseFunc('abs')" id="func-btn-abs" class="py-2.5 px-3 rounded-xl font-mono-math text-xs sm:text-sm font-bold bg-slate-100 hover:bg-slate-200 text-slate-700 transition cursor-pointer">
                f(x) = |x|
              </button>
              <button onclick="setBaseFunc('linear')" id="func-btn-linear" class="py-2.5 px-3 rounded-xl font-mono-math text-xs sm:text-sm font-bold bg-slate-100 hover:bg-slate-200 text-slate-700 transition cursor-pointer">
                f(x) = x
              </button>
            </div>
          </div>

          <!-- Step 2: Transformation Mode Toggle -->
          <div class="space-y-2">
            <label class="block text-xs font-bold uppercase tracking-wide text-slate-600">2. Mode Transformasi</label>
            <div class="grid grid-cols-3 gap-2">
              <button onclick="setTransformMode('translate')" id="mode-btn-translate" class="py-2 px-2.5 rounded-xl text-xs font-bold bg-emerald-600 text-white shadow transition cursor-pointer">
                Translasi T(a,b)
              </button>
              <button onclick="setTransformMode('reflectX')" id="mode-btn-reflectX" class="py-2 px-2.5 rounded-xl text-xs font-bold bg-slate-100 hover:bg-slate-200 text-slate-700 transition cursor-pointer">
                Refleksi Sb-X
              </button>
              <button onclick="setTransformMode('reflectY')" id="mode-btn-reflectY" class="py-2 px-2.5 rounded-xl text-xs font-bold bg-slate-100 hover:bg-slate-200 text-slate-700 transition cursor-pointer">
                Refleksi Sb-Y
              </button>
            </div>
          </div>

          <!-- Step 3: Translation Sliders (Active in Translasi Mode) -->
          <div id="translation-controls" class="space-y-4 bg-slate-50 p-4 rounded-2xl border border-slate-200">
            <!-- Horizontal Shift a -->
            <div>
              <div class="flex justify-between items-center mb-1.5">
                <label for="slider-a" class="text-xs font-bold text-slate-700">
                  Geser Horizontal (<span class="font-mono-math text-blue-600">a</span>)
                </label>
                <span id="val-a-badge" class="font-mono-math text-xs font-bold px-2.5 py-0.5 rounded-lg bg-blue-100 text-blue-800">
                  a = 3 (Kanan 3)
                </span>
              </div>
              <input type="range" id="slider-a" min="-5" max="5" step="1" value="3" class="w-full" oninput="onSliderChange()" />
              <div class="flex justify-between text-[10px] text-slate-400 font-mono-math mt-1">
                <span>-5 (Kiri)</span>
                <span>0</span>
                <span>+5 (Kanan)</span>
              </div>
            </div>

            <!-- Vertical Shift b -->
            <div>
              <div class="flex justify-between items-center mb-1.5">
                <label for="slider-b" class="text-xs font-bold text-slate-700">
                  Geser Vertikal (<span class="font-mono-math text-emerald-600">b</span>)
                </label>
                <span id="val-b-badge" class="font-mono-math text-xs font-bold px-2.5 py-0.5 rounded-lg bg-emerald-100 text-emerald-800">
                  b = 2 (Atas 2)
                </span>
              </div>
              <input type="range" id="slider-b" min="-5" max="5" step="1" value="2" class="w-full slider-b" oninput="onSliderChange()" />
              <div class="flex justify-between text-[10px] text-slate-400 font-mono-math mt-1">
                <span>-5 (Bawah)</span>
                <span>0</span>
                <span>+5 (Atas)</span>
              </div>
            </div>
          </div>

          <!-- Reflection Info Banner (Shown when Reflection Mode is active) -->
          <div id="reflection-info-box" class="hidden bg-purple-50 p-4 rounded-2xl border border-purple-200 text-xs text-purple-900 space-y-1.5">
            <div class="font-extrabold text-sm flex items-center gap-1.5">
              <span>🪞 Mode Perbandingan Refleksi Aktif</span>
            </div>
            <p id="reflection-desc" class="leading-relaxed">
              Pencerminan terhadap Sumbu-X mengubah setiap titik (x, y) menjadi (x, -y), sehingga grafik terbalik secara vertikal.
            </p>
          </div>

          <!-- Live Equation Display -->
          <div class="bg-slate-900 text-white rounded-2xl p-4 space-y-2 shadow-inner">
            <div class="flex items-center justify-between text-[11px] text-slate-400">
              <span>PERSAMAAN BAYANGAN REAL-TIME</span>
              <span id="vector-badge" class="font-mono-math text-amber-400 font-bold">T = (3, 2)</span>
            </div>
            <div class="font-mono-math text-sm sm:text-base font-bold text-emerald-400 break-words" id="live-formula-general">
              y = f(x - 3) + 2
            </div>
            <div class="font-mono-math text-base sm:text-lg font-extrabold text-white border-t border-slate-700 pt-2" id="live-formula-specific">
              y' = (x - 3)² + 2
            </div>
          </div>

          <!-- Action Buttons -->
          <div class="flex flex-wrap gap-2.5 pt-1">
            <button onclick="triggerShiftAnimation()" class="flex-1 bg-gradient-to-r from-blue-600 to-indigo-600 hover:from-blue-700 hover:to-indigo-700 text-white font-extrabold py-3 px-4 rounded-2xl shadow-md hover:shadow-lg transition flex items-center justify-center gap-2 cursor-pointer text-xs sm:text-sm">
              <svg class="w-4 h-4" fill="currentColor" viewBox="0 0 20 20">
                <path d="M6.3 2.841A1.5 1.5 0 004 4.11V15.89a1.5 1.5 0 002.3 1.269l9.344-5.89a1.5 1.5 0 000-2.538L6.3 2.84z" />
              </svg>
              <span>Putar Animasi Pergeseran</span>
            </button>
            <button onclick="resetSimulation()" class="bg-slate-200 hover:bg-slate-300 text-slate-700 font-bold py-3 px-4 rounded-2xl transition cursor-pointer text-xs sm:text-sm">
              Reset
            </button>
          </div>
        </div>

        <!-- Right Interactive Canvas Panel (7 cols) -->
        <div class="lg:col-span-7 card-adventure rounded-3xl p-4 sm:p-5 space-y-3">
          <div class="flex flex-wrap items-center justify-between gap-2 px-1">
            <div class="flex items-center gap-4 text-xs font-bold">
              <span class="flex items-center gap-1.5 text-slate-500">
                <span class="w-4 h-1 bg-slate-400 inline-block border-b-2 border-dashed border-slate-500"></span>
                Fungsi Asal f(x)
              </span>
              <span class="flex items-center gap-1.5 text-blue-700">
                <span class="w-4 h-1.5 bg-blue-600 rounded-full inline-block"></span>
                Bayangan Hasil Transformasi
              </span>
            </div>
            <span id="anim-status-pill" class="text-[11px] font-bold px-2.5 py-1 rounded-full bg-emerald-100 text-emerald-700">
              Drone Terbang Aktif
            </span>
          </div>

          <!-- Responsive Canvas Container -->
          <div id="canvas-wrapper" class="relative w-full h-[360px] sm:h-[430px] rounded-2xl overflow-hidden border border-slate-200 bg-white shadow-inner">
            <canvas id="simCanvas"></canvas>
          </div>

          <div class="flex flex-wrap items-center justify-between gap-2 text-xs text-slate-500 px-1">
            <span>💡 <strong>Tips:</strong> Perhatikan titik puncak/acuan <span class="font-mono-math font-bold text-slate-700">(0, 0)</span> yang berpindah mengikuti panah vektor!</span>
            <button onclick="switchTab(2)" class="text-blue-600 hover:text-blue-800 font-bold underline cursor-pointer">
              Lanjut ke Tantangan Soal →
            </button>
          </div>
        </div>

      </div>
    </section>

    <!-- ==================== TAB 2: TANTANGAN CONTOH SOAL INTERAKTIF ==================== -->
    <section id="tab-panel-2" class="hidden space-y-6">
      
      <!-- Worked Example Card (Contoh Soal & Pembahasan) -->
      <div class="card-adventure rounded-3xl p-6 sm:p-8 space-y-5">
        <div class="flex flex-wrap items-center justify-between gap-3">
          <div>
            <span class="text-xs font-bold uppercase tracking-wider px-3 py-1 rounded-full bg-amber-100 text-amber-800">
              Studi Kasus Petualangan #1
            </span>
            <h2 class="text-xl sm:text-2xl font-extrabold text-slate-900 mt-2">
              Contoh Soal: Jalur Drone Pengantar Logistik
            </h2>
          </div>
          <button onclick="previewExampleOnCanvas()" class="bg-blue-50 hover:bg-blue-100 text-blue-700 border border-blue-200 font-bold px-4 py-2.5 rounded-2xl text-xs sm:text-sm transition cursor-pointer flex items-center gap-2">
            <span>👁️ Lihat Animasi Soal Ini di Grafik</span>
          </button>
        </div>

        <div class="bg-slate-50 border border-slate-200 rounded-2xl p-5 text-sm sm:text-base text-slate-700 leading-relaxed">
          Sebuah drone pengantar paket melintasi lintasan awal berbentuk parabola dasar <span class="font-mono-math font-bold text-slate-900 bg-white px-2 py-0.5 rounded border">f(x) = x²</span>. Karena hembusan angin lintang dan penyesuaian ketinggian landasan tujuan, lintasan drone tersebut mengalami translasi sejauh <strong>3 satuan ke kanan</strong> dan <strong>2 satuan ke atas</strong>. Tentukan persamaan lintasan baru drone tersebut!
        </div>

        <div>
          <button onclick="toggleSolution()" id="toggle-sol-btn" class="bg-emerald-600 hover:bg-emerald-700 text-white font-bold px-5 py-2.5 rounded-2xl text-xs sm:text-sm shadow transition cursor-pointer">
            📖 Buka Langkah Pembahasan
          </button>

          <div id="worked-solution-box" class="hidden mt-4 bg-emerald-50/70 border border-emerald-200 rounded-2xl p-5 space-y-3 text-sm text-slate-800">
            <h4 class="font-extrabold text-emerald-900 text-base">Langkah Penyelesaian:</h4>
            <ol class="list-decimal list-inside space-y-2">
              <li>
                <strong>Identifikasi fungsi asal:</strong> <span class="font-mono-math font-bold">f(x) = x²</span>
              </li>
              <li>
                <strong>Tentukan komponen vektor translasi <span class="font-mono-math">T = (a, b)</span>:</strong>
                <ul class="list-disc list-inside ml-5 mt-1 text-slate-700">
                  <li>Geser 3 satuan ke <strong>kanan</strong> → <span class="font-mono-math font-bold text-blue-700">a = +3</span></li>
                  <li>Geser 2 satuan ke <strong>atas</strong> → <span class="font-mono-math font-bold text-emerald-700">b = +2</span></li>
                </ul>
              </li>
              <li>
                <strong>Substitusikan ke rumus translasi fungsi <span class="font-mono-math">y' = f(x - a) + b</span>:</strong>
                <div class="font-mono-math bg-white p-3 rounded-xl border border-emerald-200 mt-1 text-slate-900 font-bold">
                  y' = f(x - 3) + 2 = (x - 3)² + 2
                </div>
              </li>
              <li>
                <strong>Bentuk jabaran (opsional):</strong>
                <div class="font-mono-math bg-white p-3 rounded-xl border border-emerald-200 mt-1 text-slate-900">
                  y' = (x² - 6x + 9) + 2 = <strong>x² - 6x + 11</strong>
                </div>
              </li>
            </ol>
          </div>
        </div>
      </div>

      <!-- Interactive Mini Quiz Mission -->
      <div class="card-adventure rounded-3xl p-6 sm:p-8 space-y-6">
        <div class="flex flex-wrap items-center justify-between gap-2">
          <div>
            <span class="text-xs font-bold uppercase tracking-wider px-3 py-1 rounded-full bg-indigo-100 text-indigo-800">
              Uji Ketangkasan Navigator
            </span>
            <h3 class="text-xl font-extrabold text-slate-900 mt-1.5">
              Tantangan Interaktif (2 Misi)
            </h3>
          </div>
          <span id="quiz-score-badge" class="text-xs font-extrabold px-3 py-1.5 rounded-xl bg-slate-100 text-slate-700">
            Misi Selesai: 0 / 2
          </span>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
          <!-- Quiz 1: Multiple Choice -->
          <div class="bg-slate-50 border border-slate-200 rounded-2xl p-5 flex flex-col justify-between space-y-4">
            <div class="space-y-3">
              <div class="flex items-center justify-between">
                <span class="text-xs font-extrabold text-blue-700 uppercase">Misi 1 • Jembatan Portal</span>
                <span class="text-xs font-bold text-amber-600">+25 XP</span>
              </div>
              <p class="text-sm text-slate-800 font-medium leading-relaxed">
                Grafik fungsi <span class="font-mono-math font-bold">f(x) = |x|</span> digeser sejauh <strong>4 satuan ke kiri</strong> dan <strong>3 satuan ke bawah</strong> untuk membuka gerbang portal. Persamaan bayangan fungsinya adalah...
              </p>
              <div class="space-y-2" id="q1-options">
                <button onclick="checkQuiz1('A', this)" class="w-full text-left p-3 rounded-xl bg-white hover:bg-blue-50 border border-slate-200 font-mono-math text-xs sm:text-sm font-bold transition cursor-pointer">
                  A. y = |x - 4| - 3
                </button>
                <button onclick="checkQuiz1('B', this)" class="w-full text-left p-3 rounded-xl bg-white hover:bg-blue-50 border border-slate-200 font-mono-math text-xs sm:text-sm font-bold transition cursor-pointer">
                  B. y = |x + 4| - 3
                </button>
                <button onclick="checkQuiz1('C', this)" class="w-full text-left p-3 rounded-xl bg-white hover:bg-blue-50 border border-slate-200 font-mono-math text-xs sm:text-sm font-bold transition cursor-pointer">
                  C. y = |x + 4| + 3
                </button>
                <button onclick="checkQuiz1('D', this)" class="w-full text-left p-3 rounded-xl bg-white hover:bg-blue-50 border border-slate-200 font-mono-math text-xs sm:text-sm font-bold transition cursor-pointer">
                  D. y = -|x + 4| - 3
                </button>
              </div>
            </div>
            <div id="q1-feedback" class="hidden text-xs p-3 rounded-xl font-semibold"></div>
          </div>

          <!-- Quiz 2: Interactive Input (a, b) + Mini Visual Feedback -->
          <div class="bg-slate-50 border border-slate-200 rounded-2xl p-5 flex flex-col justify-between space-y-4">
            <div class="space-y-3">
              <div class="flex items-center justify-between">
                <span class="text-xs font-extrabold text-emerald-700 uppercase">Misi 2 • Kalibrasi Radar</span>
                <span class="text-xs font-bold text-amber-600">+25 XP</span>
              </div>
              <p class="text-sm text-slate-800 font-medium leading-relaxed">
                Diketahui fungsi asal <span class="font-mono-math font-bold">f(x) = x²</span> bertransformasi menjadi <span class="font-mono-math font-bold text-emerald-700">g(x) = (x + 2)² - 5</span>. Masukkan nilai komponen vektor translasi <span class="font-mono-math font-bold">T = (a, b)</span> yang tepat!
              </p>

              <div class="grid grid-cols-2 gap-3 pt-1">
                <div>
                  <label for="input-q2-a" class="block text-xs font-bold text-slate-600 mb-1">Nilai a (Horizontal):</label>
                  <input type="number" id="input-q2-a" placeholder="Contoh: -2" class="w-full px-3.5 py-2.5 rounded-xl bg-white border border-slate-300 font-mono-math text-sm font-bold focus:outline-none focus:ring-2 focus:ring-emerald-500" />
                </div>
                <div>
                  <label for="input-q2-b" class="block text-xs font-bold text-slate-600 mb-1">Nilai b (Vertikal):</label>
                  <input type="number" id="input-q2-b" placeholder="Contoh: -5" class="w-full px-3.5 py-2.5 rounded-xl bg-white border border-slate-300 font-mono-math text-sm font-bold focus:outline-none focus:ring-2 focus:ring-emerald-500" />
                </div>
              </div>

              <button onclick="checkQuiz2()" class="w-full bg-emerald-600 hover:bg-emerald-700 text-white font-extrabold py-2.5 px-4 rounded-xl text-xs sm:text-sm shadow transition cursor-pointer">
                Periksa Kalibrasi & Simulasikan
              </button>
            </div>

            <div id="q2-feedback" class="hidden text-xs p-3 rounded-xl font-semibold"></div>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== TAB 3: REFLEKSI PEMBELAJARAN ==================== -->
    <section id="tab-panel-3" class="hidden space-y-6">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
        
        <!-- Reflection Form (7 cols) -->
        <div class="lg:col-span-7 card-adventure rounded-3xl p-6 sm:p-8 space-y-5">
          <div>
            <span class="text-xs font-bold uppercase tracking-wider px-3 py-1 rounded-full bg-purple-100 text-purple-800">
              Catatan Kapten
            </span>
            <h2 class="text-xl sm:text-2xl font-extrabold text-slate-900 mt-2">
              Refleksi Pembelajaran
            </h2>
            <p class="text-xs sm:text-sm text-slate-600 mt-1">
              Tuliskan pemikiranmu setelah mencoba simulasi animasi dan tantangan soal untuk mencetak sertifikat petualanganmu!
            </p>
          </div>

          <div class="space-y-4">
            <div>
              <label for="student-name" class="block text-xs font-bold text-slate-700 mb-1">Nama Lengkap / Nama Tim Petualang</label>
              <input type="text" id="student-name" placeholder="Masukkan namamu di sini..." class="w-full px-4 py-2.5 rounded-xl bg-slate-50 border border-slate-300 text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-purple-500" />
            </div>

            <div>
              <label for="refl-1" class="block text-xs font-bold text-slate-700 mb-1">
                1. Mengapa pergeseran ke kanan sejauh <span class="font-mono-math">a</span> satuan ditulis sebagai <span class="font-mono-math">f(x - a)</span> dan bukan <span class="font-mono-math">f(x + a)</span>? Jelaskan dengan bahasamu sendiri!
              </label>
              <textarea id="refl-1" rows="2" placeholder="Tulis pemahamanmu..." class="w-full px-4 py-2.5 rounded-xl bg-slate-50 border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-purple-500"></textarea>
            </div>

            <div>
              <label for="refl-2" class="block text-xs font-bold text-slate-700 mb-1">
                2. Apa perbedaan paling mencolok yang kamu lihat pada animasi antara grafik yang mengalami <strong>translasi</strong> dan <strong>refleksi</strong>?
              </label>
              <textarea id="refl-2" rows="2" placeholder="Ceritakan hasil pengamatanmu pada animasi..." class="w-full px-4 py-2.5 rounded-xl bg-slate-50 border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-purple-500"></textarea>
            </div>

            <div>
              <label class="block text-xs font-bold text-slate-700 mb-1.5">
                3. Seberapa paham kamu dengan materi Translasi Fungsi hari ini?
              </label>
              <div class="grid grid-cols-3 gap-2">
                <button type="button" onclick="selectMood('Sangat Paham & Siap Tantangan!', this)" class="mood-btn p-2.5 rounded-xl border border-slate-200 bg-slate-50 hover:bg-purple-50 text-xs font-bold text-center cursor-pointer transition">
                  🤩 Sangat Paham
                </button>
                <button type="button" onclick="selectMood('Cukup Paham, Perlu Latihan Lagi', this)" class="mood-btn p-2.5 rounded-xl border border-slate-200 bg-slate-50 hover:bg-purple-50 text-xs font-bold text-center cursor-pointer transition">
                  🙂 Cukup Paham
                </button>
                <button type="button" onclick="selectMood('Masih Bingung Tanda (+) dan (-)', this)" class="mood-btn p-2.5 rounded-xl border border-slate-200 bg-slate-50 hover:bg-purple-50 text-xs font-bold text-center cursor-pointer transition">
                  🤔 Perlu Bimbingan
                </button>
              </div>
            </div>

            <div id="refl-error" class="hidden text-xs font-bold text-rose-600 bg-rose-50 border border-rose-200 p-3 rounded-xl"></div>

            <button onclick="generateCertificate()" class="w-full bg-gradient-to-r from-purple-600 to-indigo-600 hover:from-purple-700 hover:to-indigo-700 text-white font-extrabold py-3.5 px-5 rounded-2xl shadow-lg transition cursor-pointer text-sm">
              🏅 Simpan Refleksi & Terbitkan Sertifikat Petualangan
            </button>
          </div>
        </div>

        <!-- Certificate Preview Card (5 cols) -->
        <div class="lg:col-span-5 flex flex-col justify-center">
          <div id="certificate-card" class="rounded-3xl p-6 sm:p-7 bg-gradient-to-br from-amber-50 via-white to-blue-50 border-2 border-amber-300 shadow-xl relative overflow-hidden space-y-4">
            <div class="flex items-center justify-between border-b border-amber-200 pb-3">
              <div>
                <div class="text-[10px] font-extrabold uppercase tracking-widest text-amber-700">Sertifikat Penyelesaian Misi</div>
                <div class="text-base font-extrabold text-slate-900">Navigator Transformasi Fungsi</div>
              </div>
              <div class="w-11 h-11 rounded-full bg-amber-400 text-slate-900 flex items-center justify-center font-extrabold text-xl shadow">
                🏆
              </div>
            </div>

            <div class="space-y-1 text-center py-2">
              <p class="text-xs text-slate-500">Diberikan dengan bangga kepada:</p>
              <h3 id="cert-name" class="text-xl sm:text-2xl font-extrabold text-blue-700 underline decoration-amber-400 decoration-2 underline-offset-4">
                Kapten Petualang
              </h3>
              <p class="text-xs text-slate-600 pt-1">
                Telah menyelesaikan eksplorasi animasi <strong>Translasi & Refleksi Fungsi</strong> dengan perolehan:
              </p>
              <div class="inline-block mt-2 px-4 py-1.5 rounded-full bg-slate-900 text-amber-400 font-mono-math text-sm font-extrabold" id="cert-xp">
                0 / 100 XP
              </div>
            </div>

            <div class="bg-white/90 rounded-2xl p-3.5 border border-slate-200 text-xs space-y-1.5 text-slate-700">
              <div><strong>Status Pemahaman:</strong> <span id="cert-mood" class="text-purple-700 font-semibold">Belum diisi</span></div>
              <div><strong>Catatan Refleksi:</strong> <span id="cert-summary" class="italic text-slate-600">Lengkapi formulir di samping untuk menampilkan ringkasan refleksimu.</span></div>
            </div>

            <div class="flex items-center justify-between pt-1 text-[11px] text-slate-400">
              <span id="cert-date">Sumber Belajar Matematika SMA</span>
              <button onclick="copyCertificateSummary()" class="text-blue-600 hover:text-blue-800 font-bold underline cursor-pointer">
                Salin Ringkasan
              </button>
            </div>
          </div>

          <!-- Toast message for copy feedback -->
          <div id="copy-toast" class="hidden mt-3 text-center text-xs font-bold text-emerald-700 bg-emerald-100 border border-emerald-200 py-2 px-4 rounded-xl">
            Ringkasan refleksi berhasil disalin ke papan klip!
          </div>
        </div>

      </div>
    </section>

  </main>

  <script>
    // ==================== GLOBAL STATE ====================
    const state = {
      activeTab: 0,
      xp: 0,
      xpMilestones: new Set(),
      baseFunc: 'quad',         // 'quad' | 'abs' | 'linear'
      transformMode: 'translate', // 'translate' | 'reflectX' | 'reflectY'
      a: 3,
      b: 2,
      // Animation interpolation progress (0 = original position, 1 = full transformed position)
      morphProgress: 1,
      isMorphing: false,
      morphStartTime: 0,
      morphDuration: 1400, // ms
      // Continuous drone patrol parameter t in [-3.5, 3.5]
      droneParam: -3.5,
      droneDir: 1,
      lastFrameTime: 0,
      // Quiz tracking
      q1Solved: false,
      q2Solved: false,
      selectedMood: ''
    };

    // ==================== XP & NAVIGATION SYSTEM ====================
    function addXP(amount, reason) {
      if (state.xpMilestones.has(reason)) return;
      state.xpMilestones.add(reason);
      state.xp = Math.min(100, state.xp + amount);
      document.getElementById('xp-display').textContent = `${state.xp} / 100 XP`;
      document.getElementById('cert-xp').textContent = `${state.xp} / 100 XP`;
    }

    function switchTab(index) {
      state.activeTab = index;
      for (let i = 0; i < 4; i++) {
        const panel = document.getElementById(`tab-panel-${i}`);
        const btn = document.getElementById(`tab-btn-${i}`);
        if (i === index) {
          panel.classList.remove('hidden');
          btn.className = 'tab-btn-active flex items-center gap-2 px-4 py-2.5 rounded-2xl text-xs sm:text-sm font-bold transition-all cursor-pointer';
        } else {
          panel.classList.add('hidden');
          btn.className = 'bg-white hover:bg-slate-100 text-slate-700 border border-slate-200 flex items-center gap-2 px-4 py-2.5 rounded-2xl text-xs sm:text-sm font-bold transition-all cursor-pointer';
        }
      }

      if (index === 1) {
        addXP(15, 'Membuka Laboratorium Animasi');
        setTimeout(() => {
          resizeCanvas();
          triggerShiftAnimation();
        }, 40);
      }
    }

    // ==================== SIMULATION CONTROLS ====================
    function setBaseFunc(fn) {
      state.baseFunc = fn;
      ['quad', 'abs', 'linear'].forEach(key => {
        const btn = document.getElementById(`func-btn-${key}`);
        if (key === fn) {
          btn.className = 'py-2.5 px-3 rounded-xl font-mono-math text-xs sm:text-sm font-bold bg-blue-600 text-white shadow transition cursor-pointer';
        } else {
          btn.className = 'py-2.5 px-3 rounded-xl font-mono-math text-xs sm:text-sm font-bold bg-slate-100 hover:bg-slate-200 text-slate-700 transition cursor-pointer';
        }
      });
      updateFormulaUI();
      triggerShiftAnimation();
    }

    function setTransformMode(mode) {
      state.transformMode = mode;
      ['translate', 'reflectX', 'reflectY'].forEach(key => {
        const btn = document.getElementById(`mode-btn-${key}`);
        if (key === mode) {
          const activeColor = key === 'translate' ? 'bg-emerald-600' : 'bg-purple-600';
          btn.className = `py-2 px-2.5 rounded-xl text-xs font-bold ${activeColor} text-white shadow transition cursor-pointer`;
        } else {
          btn.className = 'py-2 px-2.5 rounded-xl text-xs font-bold bg-slate-100 hover:bg-slate-200 text-slate-700 transition cursor-pointer';
        }
      });

      const transControls = document.getElementById('translation-controls');
      const reflBox = document.getElementById('reflection-info-box');
      const reflDesc = document.getElementById('reflection-desc');

      if (mode === 'translate') {
        transControls.classList.remove('hidden');
        reflBox.classList.add('hidden');
      } else {
        transControls.classList.add('hidden');
        reflBox.classList.remove('hidden');
        if (mode === 'reflectX') {
          reflDesc.textContent = 'Pencerminan terhadap Sumbu-X mengubah y = f(x) menjadi y = -f(x). Setiap titik (x, y) dipantulkan ke (x, -y) sehingga kurva terbalik atas-bawah.';
        } else {
          reflDesc.textContent = 'Pencerminan terhadap Sumbu-Y mengubah y = f(x) menjadi y = f(-x). Setiap titik (x, y) dipantulkan ke (-x, y) sehingga kurva terbalik kiri-kanan.';
        }
      }

      updateFormulaUI();
      triggerShiftAnimation();
    }

    function onSliderChange() {
      state.a = parseInt(document.getElementById('slider-a').value, 10);
      state.b = parseInt(document.getElementById('slider-b').value, 10);
      state.morphProgress = 1;
      state.isMorphing = false;
      updateFormulaUI();
    }

    function resetSimulation() {
      state.a = 0;
      state.b = 0;
      document.getElementById('slider-a').value = 0;
      document.getElementById('slider-b').value = 0;
      setBaseFunc('quad');
      setTransformMode('translate');
    }

    function triggerShiftAnimation() {
      state.morphProgress = 0;
      state.isMorphing = true;
      state.morphStartTime = performance.now();
      addXP(15, 'Memutar Animasi Pergeseran');
    }

    function updateFormulaUI() {
      const a = state.a;
      const b = state.b;

      // Update slider badges
      const dirA = a > 0 ? `Kanan ${a}` : (a < 0 ? `Kiri ${Math.abs(a)}` : 'Diam');
      const dirB = b > 0 ? `Atas ${b}` : (b < 0 ? `Bawah ${Math.abs(b)}` : 'Diam');
      document.getElementById('val-a-badge').textContent = `a = ${a} (${dirA})`;
      document.getElementById('val-b-badge').textContent = `b = ${b} (${dirB})`;

      const vecBadge = document.getElementById('vector-badge');
      const genEl = document.getElementById('live-formula-general');
      const specEl = document.getElementById('live-formula-specific');

      if (state.transformMode === 'translate') {
        vecBadge.textContent = `T = (${a}, ${b})`;
        const innerX = a === 0 ? 'x' : (a > 0 ? `(x - ${a})` : `(x + ${Math.abs(a)})`);
        const outerB = b === 0 ? '' : (b > 0 ? ` + ${b}` : ` - ${Math.abs(b)}`);
        genEl.textContent = `y' = f${a === 0 ? '(x)' : innerX}${outerB}`;

        if (state.baseFunc === 'quad') {
          specEl.textContent = `y' = ${innerX}²${outerB}`;
        } else if (state.baseFunc === 'abs') {
          const absInner = a === 0 ? '|x|' : (a > 0 ? `|x - ${a}|` : `|x + ${Math.abs(a)}|`);
          specEl.textContent = `y' = ${absInner}${outerB}`;
        } else {
          specEl.textContent = `y' = ${innerX}${outerB}`;
        }
      } else if (state.transformMode === 'reflectX') {
        vecBadge.textContent = 'Cermin Sumbu-X';
        genEl.textContent = `y' = -f(x)`;
        if (state.baseFunc === 'quad') specEl.textContent = `y' = -x²`;
        else if (state.baseFunc === 'abs') specEl.textContent = `y' = -|x|`;
        else specEl.textContent = `y' = -x`;
      } else {
        vecBadge.textContent = 'Cermin Sumbu-Y';
        genEl.textContent = `y' = f(-x)`;
        if (state.baseFunc === 'quad') specEl.textContent = `y' = (-x)² = x²`;
        else if (state.baseFunc === 'abs') specEl.textContent = `y' = |-x| = |x|`;
        else specEl.textContent = `y' = -x`;
      }
    }

    // ==================== MATH EVALUATION & CANVAS ENGINE ====================
    const canvas = document.getElementById('simCanvas');
    const ctx = canvas.getContext('2d');

    function evalBase(x) {
      if (state.baseFunc === 'quad') return x * x;
      if (state.baseFunc === 'abs') return Math.abs(x);
      return x;
    }

    // Returns { x: transformedX, y: transformedY } for a point (x, evalBase(x)) at progress p in [0, 1]
    function transformPoint(x, p) {
      const y0 = evalBase(x);
      if (state.transformMode === 'translate') {
        return {
          x: x + p * state.a,
          y: y0 + p * state.b
        };
      } else if (state.transformMode === 'reflectX') {
        // Interpolate y from y0 to -y0
        return {
          x: x,
          y: y0 * (1 - 2 * p)
        };
      } else {
        // Interpolate x from x to -x
        return {
          x: x * (1 - 2 * p),
          y: y0
        };
      }
    }

    function resizeCanvas() {
      const wrapper = document.getElementById('canvas-wrapper');
      if (!wrapper) return;
      const rect = wrapper.getBoundingClientRect();
      const dpr = window.devicePixelRatio || 1;
      canvas.width = rect.width * dpr;
      canvas.height = rect.height * dpr;
      ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
    }

    window.addEventListener('resize', () => {
      if (state.activeTab === 1) resizeCanvas();
    });

    function easeInOutCubic(t) {
      return t < 0.5 ? 4 * t * t * t : 1 - Math.pow(-2 * t + 2, 3) / 2;
    }

    function drawArrow(ctx, fromX, fromY, toX, toY, color, width = 2.5) {
      const dx = toX - fromX;
      const dy = toY - fromY;
      const len = Math.hypot(dx, dy);
      if (len < 4) return;
      const angle = Math.atan2(dy, dx);
      const headLen = 10;

      ctx.save();
      ctx.strokeStyle = color;
      ctx.fillStyle = color;
      ctx.lineWidth = width;
      ctx.beginPath();
      ctx.moveTo(fromX, fromY);
      ctx.lineTo(toX, toY);
      ctx.stroke();

      ctx.beginPath();
      ctx.moveTo(toX, toY);
      ctx.lineTo(toX - headLen * Math.cos(angle - Math.PI / 6), toY - headLen * Math.sin(angle - Math.PI / 6));
      ctx.lineTo(toX - headLen * Math.cos(angle + Math.PI / 6), toY - headLen * Math.sin(angle + Math.PI / 6));
      ctx.closePath();
      ctx.fill();
      ctx.restore();
    }

    function drawDrone(ctx, px, py, color) {
      ctx.save();
      ctx.translate(px, py);

      // Glow aura
      ctx.beginPath();
      ctx.arc(0, 0, 15, 0, Math.PI * 2);
      ctx.fillStyle = 'rgba(37, 99, 235, 0.16)';
      ctx.fill();

      // Drone arms
      ctx.strokeStyle = '#1e293b';
      ctx.lineWidth = 2.5;
      ctx.beginPath();
      ctx.moveTo(-10, -5);
      ctx.lineTo(10, 5);
      ctx.moveTo(10, -5);
      ctx.lineTo(-10, 5);
      ctx.stroke();

      // Rotors
      ctx.fillStyle = '#38bdf8';
      [[-10, -5], [10, -5], [-10, 5], [10, 5]].forEach(([rx, ry]) => {
        ctx.beginPath();
        ctx.ellipse(rx, ry - 2, 5, 1.8, 0, 0, Math.PI * 2);
        ctx.fill();
      });

      // Core body
      ctx.beginPath();
      ctx.arc(0, 0, 6, 0, Math.PI * 2);
      ctx.fillStyle = color;
      ctx.fill();
      ctx.lineWidth = 2;
      ctx.strokeStyle = '#ffffff';
      ctx.stroke();

      ctx.restore();
    }

    function renderSimulation(timestamp) {
      if (!state.lastFrameTime) state.lastFrameTime = timestamp;
      const dt = (timestamp - state.lastFrameTime) / 1000;
      state.lastFrameTime = timestamp;

      // Update shift morph animation
      if (state.isMorphing) {
        const elapsed = timestamp - state.morphStartTime;
        const rawT = Math.min(1, elapsed / state.morphDuration);
        state.morphProgress = easeInOutCubic(rawT);
        if (rawT >= 1) {
          state.isMorphing = false;
        }
      }

      // Update patrol drone position along curve
      state.droneParam += state.droneDir * dt * 2.1;
      if (state.droneParam > 3.2) {
        state.droneParam = 3.2;
        state.droneDir = -1;
      } else if (state.droneParam < -3.2) {
        state.droneParam = -3.2;
        state.droneDir = 1;
      }

      // Only draw when Tab 1 is visible
      if (state.activeTab === 1 && canvas.width > 0 && canvas.height > 0) {
        const wrapper = document.getElementById('canvas-wrapper');
        const W = wrapper.clientWidth;
        const H = wrapper.clientHeight;

        ctx.clearRect(0, 0, W, H);

        // Coordinate scale: ~16 units horizontally
        const scale = Math.max(22, Math.min(W, H) / 14);
        const originX = W / 2;
        const originY = H / 2 + 20;

        const toScreenX = (mathX) => originX + mathX * scale;
        const toScreenY = (mathY) => originY - mathY * scale;

        // 1. Draw Grid Lines
        ctx.lineWidth = 1;
        const maxGridX = Math.ceil(W / (2 * scale)) + 1;
        const maxGridY = Math.ceil(H / (2 * scale)) + 1;

        for (let gx = -maxGridX; gx <= maxGridX; gx++) {
          const sx = toScreenX(gx);
          ctx.strokeStyle = gx === 0 ? '#64748b' : '#f1f5f9';
          ctx.lineWidth = gx === 0 ? 2 : 1;
          ctx.beginPath();
          ctx.moveTo(sx, 0);
          ctx.lineTo(sx, H);
          ctx.stroke();

          if (gx !== 0 && gx % 2 === 0) {
            ctx.fillStyle = '#94a3b8';
            ctx.font = '600 10px "JetBrains Mono", monospace';
            ctx.fillText(gx, sx - 6, originY + 14);
          }
        }

        for (let gy = -maxGridY; gy <= maxGridY; gy++) {
          const sy = toScreenY(gy);
          ctx.strokeStyle = gy === 0 ? '#64748b' : '#f1f5f9';
          ctx.lineWidth = gy === 0 ? 2 : 1;
          ctx.beginPath();
          ctx.moveTo(0, sy);
          ctx.lineTo(W, sy);
          ctx.stroke();

          if (gy !== 0 && gy % 2 === 0) {
            ctx.fillStyle = '#94a3b8';
            ctx.font = '600 10px "JetBrains Mono", monospace';
            ctx.fillText(gy, originX + 6, sy + 3);
          }
        }

        // Axis Labels
        ctx.fillStyle = '#475569';
        ctx.font = '700 12px "Plus Jakarta Sans", sans-serif';
        ctx.fillText('X', W - 18, originY - 8);
        ctx.fillText('Y', originX + 10, 16);
        ctx.fillText('0', originX - 12, originY + 14);

        // Highlight Mirror Axis if Reflection Mode
        if (state.transformMode === 'reflectX') {
          ctx.save();
          ctx.strokeStyle = '#9333ea';
          ctx.lineWidth = 3;
          ctx.setLineDash([8, 6]);
          ctx.beginPath();
          ctx.moveTo(0, originY);
          ctx.lineTo(W, originY);
          ctx.stroke();
          ctx.restore();
        } else if (state.transformMode === 'reflectY') {
          ctx.save();
          ctx.strokeStyle = '#9333ea';
          ctx.lineWidth = 3;
          ctx.setLineDash([8, 6]);
          ctx.beginPath();
          ctx.moveTo(originX, 0);
          ctx.lineTo(originX, H);
          ctx.stroke();
          ctx.restore();
        }

        // 2. Draw Original Function f(x) (Dashed Slate Curve)
        ctx.save();
        ctx.strokeStyle = '#94a3b8';
        ctx.lineWidth = 2.5;
        ctx.setLineDash([6, 6]);
        ctx.beginPath();
        let firstOrig = true;
        for (let x = -8; x <= 8; x += 0.08) {
          const sx = toScreenX(x);
          const sy = toScreenY(evalBase(x));
          if (sy < -100 || sy > H + 100) {
            firstOrig = true;
            continue;
          }
          if (firstOrig) {
            ctx.moveTo(sx, sy);
            firstOrig = false;
          } else {
            ctx.lineTo(sx, sy);
          }
        }
        ctx.stroke();
        ctx.restore();

        // 3. Draw Transformed Function Curve (Solid Vibrant Curve)
        const p = state.morphProgress;
        const curveColor = state.transformMode === 'translate' ? '#2563eb' : '#9333ea';
        ctx.save();
        ctx.strokeStyle = curveColor;
        ctx.lineWidth = 3.8;
        ctx.lineCap = 'round';
        ctx.beginPath();
        let firstTrans = true;
        for (let x = -8; x <= 8; x += 0.08) {
          const pt = transformPoint(x, p);
          const sx = toScreenX(pt.x);
          const sy = toScreenY(pt.y);
          if (sy < -100 || sy > H + 100) {
            firstTrans = true;
            continue;
          }
          if (firstTrans) {
            ctx.moveTo(sx, sy);
            firstTrans = false;
          } else {
            ctx.lineTo(sx, sy);
          }
        }
        ctx.stroke();
        ctx.restore();

        // 4. Draw Reference Point & Translation Vector Arrows
        const refOrigX = state.baseFunc === 'linear' ? 1 : 0;
        const refOrigY = evalBase(refOrigX);
        const refNew = transformPoint(refOrigX, p);

        const sOrigX = toScreenX(refOrigX);
        const sOrigY = toScreenY(refOrigY);
        const sNewX = toScreenX(refNew.x);
        const sNewY = toScreenY(refNew.y);

        // Original reference dot
        ctx.beginPath();
        ctx.arc(sOrigX, sOrigY, 5, 0, Math.PI * 2);
        ctx.fillStyle = '#64748b';
        ctx.fill();

        if (state.transformMode === 'translate' && (state.a !== 0 || state.b !== 0)) {
          // Horizontal component dashed arrow
          if (state.a !== 0) {
            drawArrow(ctx, sOrigX, sOrigY, sNewX, sOrigY, '#0284c7', 2);
          }
          // Vertical component dashed arrow
          if (state.b !== 0) {
            drawArrow(ctx, sNewX, sOrigY, sNewX, sNewY, '#059669', 2);
          }
          // Direct Resultant Vector T=(a, b)
          drawArrow(ctx, sOrigX, sOrigY, sNewX, sNewY, '#f59e0b', 2.8);
        } else if (state.transformMode !== 'translate') {
          // Reflection vector arrow for sample point x = 1.5
          const sampleX = 1.5;
          const sp0 = { x: sampleX, y: evalBase(sampleX) };
          const sp1 = transformPoint(sampleX, p);
          drawArrow(ctx, toScreenX(sp0.x), toScreenY(sp0.y), toScreenX(sp1.x), toScreenY(sp1.y), '#a855f7', 2.2);
        }

        // Transformed reference dot + coordinate label
        ctx.beginPath();
        ctx.arc(sNewX, sNewY, 6, 0, Math.PI * 2);
        ctx.fillStyle = '#f59e0b';
        ctx.fill();
        ctx.lineWidth = 2;
        ctx.strokeStyle = '#ffffff';
        ctx.stroke();

        ctx.fillStyle = '#1e293b';
        ctx.font = '700 11px "JetBrains Mono", monospace';
        ctx.fillText(`(${refNew.x.toFixed(1)}, ${refNew.y.toFixed(1)})`, sNewX + 10, sNewY - 8);

        // 5. Draw Moving Drone Along Transformed Curve
        const dronePt = transformPoint(state.droneParam, p);
        drawDrone(ctx, toScreenX(dronePt.x), toScreenY(dronePt.y), curveColor);
      }

      requestAnimationFrame(renderSimulation);
    }

    // ==================== TAB 2: EXAMPLES & INTERACTIVE QUIZ ====================
    function toggleSolution() {
      const box = document.getElementById('worked-solution-box');
      const btn = document.getElementById('toggle-sol-btn');
      if (box.classList.contains('hidden')) {
        box.classList.remove('hidden');
        btn.textContent = '🔼 Tutup Langkah Pembahasan';
        addXP(10, 'Membaca Pembahasan Contoh Soal');
      } else {
        box.classList.add('hidden');
        btn.textContent = '📖 Buka Langkah Pembahasan';
      }
    }

    function previewExampleOnCanvas() {
      state.a = 3;
      state.b = 2;
      document.getElementById('slider-a').value = 3;
      document.getElementById('slider-b').value = 2;
      setBaseFunc('quad');
      setTransformMode('translate');
      switchTab(1);
    }

    function updateQuizScoreUI() {
      const count = (state.q1Solved ? 1 : 0) + (state.q2Solved ? 1 : 0);
      document.getElementById('quiz-score-badge').textContent = `Misi Selesai: ${count} / 2`;
    }

    function checkQuiz1(choice, btnEl) {
      const fb = document.getElementById('q1-feedback');
      fb.classList.remove('hidden');

      if (choice === 'B') {
        fb.className = 'text-xs p-3 rounded-xl font-semibold bg-emerald-100 text-emerald-900 border border-emerald-300';
        fb.innerHTML = '🎉 <strong>Tepat Sekali!</strong> Geser ke kiri 4 satuan berarti a = -4, sehingga x - (-4) = x + 4. Geser ke bawah 3 satuan berarti b = -3. Jadi y = |x + 4| - 3.';
        btnEl.classList.add('ring-2', 'ring-emerald-500', 'bg-emerald-50');
        if (!state.q1Solved) {
          state.q1Solved = true;
          addXP(25, 'Menyelesaikan Misi Kuis 1');
          updateQuizScoreUI();
        }
      } else {
        fb.className = 'text-xs p-3 rounded-xl font-semibold bg-rose-100 text-rose-900 border border-rose-300';
        fb.innerHTML = '❌ <strong>Belum tepat.</strong> Ingat rumus y = f(x - a) + b. Jika geser ke <em>kiri</em> 4 satuan, nilai a = -4 dan b = -3. Coba pilih lagi!';
      }
    }

    function checkQuiz2() {
      const valA = parseInt(document.getElementById('input-q2-a').value, 10);
      const valB = parseInt(document.getElementById('input-q2-b').value, 10);
      const fb = document.getElementById('q2-feedback');
      fb.classList.remove('hidden');

      if (valA === -2 && valB === -5) {
        fb.className = 'text-xs p-3 rounded-xl font-semibold bg-emerald-100 text-emerald-900 border border-emerald-300 space-y-2';
        fb.innerHTML = `
          <div>🎉 <strong>Kalibrasi Berhasil!</strong> Karena g(x) = (x - (-2))² + (-5), maka kurva bergeser 2 satuan ke kiri (a = -2) dan 5 satuan ke bawah (b = -5).</div>
          <button onclick="launchQuiz2Simulation()" class="bg-blue-600 hover:bg-blue-700 text-white font-bold px-3 py-1.5 rounded-lg text-xs cursor-pointer">
            🚀 Lihat Animasi T = (-2, -5) di Grafik
          </button>
        `;
        if (!state.q2Solved) {
          state.q2Solved = true;
          addXP(25, 'Menyelesaikan Misi Kuis 2');
          updateQuizScoreUI();
        }
      } else {
        fb.className = 'text-xs p-3 rounded-xl font-semibold bg-rose-100 text-rose-900 border border-rose-300';
        fb.innerHTML = '❌ <strong>Periksa kembali tandanya!</strong> Bentuk (x + 2)² sama dengan (x - (-2))², sedangkan -5 di luar kurung menunjukkan pergeseran vertikal ke bawah.';
      }
    }

    function launchQuiz2Simulation() {
      state.a = -2;
      state.b = -5;
      document.getElementById('slider-a').value = -2;
      document.getElementById('slider-b').value = -5;
      setBaseFunc('quad');
      setTransformMode('translate');
      switchTab(1);
    }

    // ==================== TAB 3: REFLECTION & CERTIFICATE ====================
    function selectMood(moodText, btnEl) {
      state.selectedMood = moodText;
      document.querySelectorAll('.mood-btn').forEach(b => {
        b.classList.remove('bg-purple-600', 'text-white', 'border-purple-600');
        b.classList.add('bg-slate-50', 'text-slate-800', 'border-slate-200');
      });
      btnEl.classList.remove('bg-slate-50', 'text-slate-800', 'border-slate-200');
      btnEl.classList.add('bg-purple-600', 'text-white', 'border-purple-600');
    }

    function generateCertificate() {
      const name = document.getElementById('student-name').value.trim();
      const r1 = document.getElementById('refl-1').value.trim();
      const r2 = document.getElementById('refl-2').value.trim();
      const errEl = document.getElementById('refl-error');

      if (!name || !r1 || !r2) {
        errEl.classList.remove('hidden');
        errEl.textContent = 'Mohon lengkapi nama dan kedua jawaban refleksi terlebih dahulu sebelum menerbitkan sertifikat.';
        return;
      }

      errEl.classList.add('hidden');
      addXP(15, 'Menyelesaikan Refleksi Pembelajaran');

      document.getElementById('cert-name').textContent = name;
      document.getElementById('cert-mood').textContent = state.selectedMood || 'Siap Melanjutkan Petualangan';
      document.getElementById('cert-summary').textContent = `"${r1}" — "${r2}"`;
      document.getElementById('cert-xp').textContent = `${state.xp} / 100 XP`;

      const now = new Date();
      document.getElementById('cert-date').textContent = now.toLocaleDateString('id-ID', {
        day: 'numeric',
        month: 'long',
        year: 'numeric'
      });
    }

    function copyCertificateSummary() {
      const name = document.getElementById('cert-name').textContent;
      const xp = document.getElementById('cert-xp').textContent;
      const mood = document.getElementById('cert-mood').textContent;
      const summary = document.getElementById('cert-summary').textContent;

      const textToCopy = `Sertifikat Petualangan Transformasi Fungsi\nNama: ${name}\nPerolehan: ${xp}\nPemahaman: ${mood}\nRefleksi: ${summary}`;

      const tempInput = document.createElement('textarea');
      tempInput.value = textToCopy;
      document.body.appendChild(tempInput);
      tempInput.select();
      document.execCommand('copy');
      document.body.removeChild(tempInput);

      const toast = document.getElementById('copy-toast');
      toast.classList.remove('hidden');
      setTimeout(() => toast.classList.add('hidden'), 3000);
    }

    // ==================== INITIALIZATION ====================
    window.onload = function () {
      updateFormulaUI();
      resizeCanvas();
      requestAnimationFrame(renderSimulation);
    };
  </script>
</body>
</html>
```
