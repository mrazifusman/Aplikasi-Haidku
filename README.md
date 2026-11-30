<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>HaidKu — Sistem Pelacak Haid & Prediksi Siklus Menstruasi Otomatis</title>

  <!-- Google Fonts: Plus Jakarta Sans & Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Plus+Jakarta+Sans:wght@500;600;700;800&display=swap" rel="stylesheet" />

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['"Plus Jakarta Sans"', 'Inter', 'sans-serif'],
            body: ['Inter', 'sans-serif'],
          },
          colors: {
            blush: {
              50: '#FFF8F9',
              100: '#FFF1F3',
              200: '#FFE4E8',
            },
            brandRose: '#F43F5E',
            brandLavender: '#8B5CF6',
            brandEmerald: '#10B981',
            ink: '#1E293B',
          },
          boxShadow: {
            soft: '0 6px 24px -4px rgba(30, 41, 59, 0.05)',
            card: '0 2px 14px -3px rgba(244, 63, 94, 0.06)',
          },
        },
      },
    };
  </script>

  <!-- Lucide Icons -->
  <script src="https://unpkg.com/lucide@latest"></script>

  <!-- Chart.js -->
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>

  <style>
    body {
      background-color: #FFF8F9;
      color: #1E293B;
      -webkit-tap-highlight-color: transparent;
    }

    /* Animasi transisi ring SVG melingkar */
    .cycle-ring-progress {
      transition: stroke-dashoffset 0.85s cubic-bezier(0.22, 1, 0.36, 1), stroke 0.4s ease;
    }

    /* Animasi transisi tampilan & modal */
    @keyframes fadeSlideUp {
      from {
        opacity: 0;
        transform: translateY(8px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }

    .animate-fade-in {
      animation: fadeSlideUp 0.25s cubic-bezier(0.16, 1, 0.3, 1) forwards;
    }

    /* Custom scrollbar lembut */
    ::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    ::-webkit-scrollbar-track {
      background: #FFF8F9;
    }
    ::-webkit-scrollbar-thumb {
      background: #FECDD3;
      border-radius: 9999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #FDA4AF;
    }

    /* Styling range slider modern */
    input[type="range"] {
      -webkit-appearance: none;
      appearance: none;
      background: transparent;
      cursor: pointer;
    }
    input[type="range"]::-webkit-slider-runnable-track {
      height: 8px;
      border-radius: 999px;
      background: #FFE4E8;
    }
    input[type="range"]::-webkit-slider-thumb {
      -webkit-appearance: none;
      appearance: none;
      height: 20px;
      width: 20px;
      border-radius: 50%;
      background: #F43F5E;
      margin-top: -6px;
      box-shadow: 0 2px 8px rgba(244, 63, 94, 0.38);
      transition: transform 0.15s ease;
    }
    input[type="range"]::-webkit-slider-thumb:hover {
      transform: scale(1.1);
    }
  </style>
</head>
<body class="min-h-screen flex flex-col antialiased selection:bg-rose-100 selection:text-rose-900">

  <!-- ==================== HEADER NAVIGASI ==================== -->
  <header class="sticky top-0 z-30 bg-[#FFF8F9]/90 backdrop-blur-md border-b border-rose-100">
    <div class="max-w-6xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between gap-3">
      <!-- Brand Logo HaidKu (Tetesan & Bulan Sabit) -->
      <button onclick="switchTab('dashboard')" class="flex items-center gap-2.5 text-left group focus:outline-none">
        <div class="w-10 h-10 rounded-2xl bg-gradient-to-br from-[#F43F5E] via-rose-500 to-[#8B5CF6] flex items-center justify-center text-white shadow-sm group-hover:scale-105 transition-transform">
          <svg class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <!-- Tetesan utama -->
            <path d="M12 2.5C12 2.5 6 9.1 6 14a6 6 0 0 0 12 0c0-4.9-6-11.5-6-11.5z" fill="currentColor" fill-opacity="0.2" />
            <!-- Bulan sabit lembut di dalam tetesan -->
            <path d="M13.6 11.2a3.1 3.1 0 1 0 2.2 5.2 3.6 3.6 0 0 1-2.2-5.2z" fill="currentColor" stroke="none" />
          </svg>
        </div>
        <div>
          <span class="font-extrabold text-lg tracking-tight text-[#1E293B] block leading-none">Haid<span class="text-[#F43F5E]">Ku</span></span>
          <span class="text-[11px] text-slate-500 font-medium hidden sm:block mt-0.5">Pelacak & Prediksi Siklus Otomatis</span>
        </div>
      </button>

      <!-- Navigasi Tab Desktop -->
      <nav aria-label="Navigasi Utama" class="hidden md:flex items-center bg-white/90 p-1 rounded-2xl border border-rose-100 shadow-2xs">
        <button data-nav="dashboard" onclick="switchTab('dashboard')" class="nav-btn px-3.5 py-2 rounded-xl text-sm font-semibold transition-all flex items-center gap-2">
          <i data-lucide="home" class="w-4 h-4"></i>
          <span>Beranda</span>
        </button>
        <button data-nav="calendar" onclick="switchTab('calendar')" class="nav-btn px-3.5 py-2 rounded-xl text-sm font-semibold transition-all flex items-center gap-2">
          <i data-lucide="calendar-days" class="w-4 h-4"></i>
          <span>Kalender</span>
        </button>
        <button data-nav="logger" onclick="switchTab('logger')" class="nav-btn px-3.5 py-2 rounded-xl text-sm font-semibold transition-all flex items-center gap-2">
          <i data-lucide="clipboard-pen-line" class="w-4 h-4"></i>
          <span>Catat Harian</span>
        </button>
        <button data-nav="analytics" onclick="switchTab('analytics')" class="nav-btn px-3.5 py-2 rounded-xl text-sm font-semibold transition-all flex items-center gap-2">
          <i data-lucide="bar-chart-3" class="w-4 h-4"></i>
          <span>Analisis & Riwayat</span>
        </button>
        <button data-nav="settings" onclick="switchTab('settings')" class="nav-btn px-3.5 py-2 rounded-xl text-sm font-semibold transition-all flex items-center gap-2">
          <i data-lucide="settings" class="w-4 h-4"></i>
          <span>Pengaturan</span>
        </button>
      </nav>

      <!-- Status Auto-Save & Tanggal Hari Ini -->
      <div class="flex items-center gap-2">
        <span id="autosave-pill" class="hidden sm:inline-flex items-center gap-1 text-[11px] font-semibold text-emerald-700 bg-emerald-50 border border-emerald-200/80 px-2.5 py-1 rounded-full">
          <i data-lucide="cloud-check" class="w-3.5 h-3.5 text-[#10B981]"></i>
          <span>Otomatis Aktif</span>
        </span>
        <div class="text-xs font-semibold text-[#1E293B] bg-white border border-rose-100 px-3 py-1.5 rounded-full shadow-2xs flex items-center gap-1.5">
          <span class="w-2 h-2 rounded-full bg-[#F43F5E] animate-pulse"></span>
          <span id="header-today-text">Memuat...</span>
        </div>
      </div>
    </div>
  </header>

  <!-- ==================== KONTEN UTAMA ==================== -->
  <main class="flex-1 max-w-6xl w-full mx-auto px-4 sm:px-6 pt-5 pb-28 md:pb-12">

    <!-- ==================== TAB 1: BERANDA (DASHBOARD OTOMATIS) ==================== -->
    <section id="view-dashboard" class="view-section animate-fade-in space-y-6">

      <!-- Banner Peringatan & Status Pintar -->
      <div id="smart-status-banner" class="rounded-3xl bg-gradient-to-r from-rose-500 via-[#F43F5E] to-[#8B5CF6] text-white p-4 sm:p-5 shadow-soft flex flex-col sm:flex-row sm:items-center justify-between gap-3">
        <div class="flex items-start sm:items-center gap-3.5">
          <div id="smart-banner-icon-box" class="w-10 h-10 rounded-2xl bg-white/20 backdrop-blur-xs flex items-center justify-center shrink-0">
            <i id="smart-banner-icon" data-lucide="sparkles" class="w-5 h-5 text-white"></i>
          </div>
          <div>
            <div class="flex items-center gap-2">
              <span class="text-[11px] font-bold uppercase tracking-wider bg-white/20 px-2 py-0.5 rounded-full">Status Otomatis HaidKu</span>
              <span id="smart-banner-chance" class="text-[11px] font-semibold text-rose-100">Peluang Kehamilan: Rendah</span>
            </div>
            <p id="smart-banner-text" class="text-sm sm:text-base font-bold mt-1 leading-snug">
              Memuat analisis siklus otomatis...
            </p>
          </div>
        </div>
        <button onclick="switchTab('calendar')" class="self-start sm:self-center shrink-0 px-3.5 py-2 rounded-xl bg-white/15 hover:bg-white/25 text-xs font-bold transition flex items-center gap-1.5">
          <span>Lihat Kalender</span>
          <i data-lucide="arrow-right" class="w-3.5 h-3.5"></i>
        </button>
      </div>

      <!-- Baris Utama: Circular Cycle Ring & Ringkasan Prediksi -->
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-stretch">

        <!-- Kartu Circular Cycle Progress Ring (SVG Interaktif) -->
        <div class="lg:col-span-7 bg-white rounded-3xl border border-rose-100 shadow-soft p-6 sm:p-8 flex flex-col justify-between relative overflow-hidden">
          <div id="dashboard-glow" class="absolute -top-24 -right-24 w-64 h-64 rounded-full bg-rose-100/60 blur-3xl pointer-events-none transition-colors duration-500"></div>

          <div class="flex items-center justify-between gap-2 mb-3 relative z-10">
            <div>
              <span class="text-xs font-semibold uppercase tracking-wider text-slate-400">Siklus Menstruasi Aktif</span>
              <h1 id="dash-greeting" class="text-lg sm:text-xl font-extrabold text-[#1E293B] mt-0.5">Halo, Sahabat HaidKu</h1>
            </div>
            <span id="dash-phase-pill" class="px-3.5 py-1.5 rounded-full text-xs font-bold bg-rose-50 text-[#F43F5E] border border-rose-200/80">
              Fase Siklus
            </span>
          </div>

          <!-- SVG Circular Progress Ring -->
          <div class="relative flex flex-col items-center justify-center my-2 sm:my-4 z-10">
            <div class="relative w-64 h-64 sm:w-72 sm:h-72 flex items-center justify-center">
              <svg id="cycle-svg" class="w-full h-full -rotate-90 transform" viewBox="0 0 260 260">
                <!-- Track Dasar -->
                <circle cx="130" cy="130" r="106" fill="none" stroke="#FFF1F3" stroke-width="18" />

                <!-- Segmen Hari Haid (Hari 1 - durasi haid) -->
                <circle id="ring-period-arc" cx="130" cy="130" r="106" fill="none" stroke="#FECDD3" stroke-width="18" stroke-linecap="round" stroke-dasharray="666" stroke-dashoffset="666" />

                <!-- Segmen Masa Subur (Emerald lembut) -->
                <circle id="ring-fertile-arc" cx="130" cy="130" r="106" fill="none" stroke="#A7F3D0" stroke-width="18" stroke-linecap="round" stroke-dasharray="666" stroke-dashoffset="666" />

                <!-- Progress Hari Siklus Aktif -->
                <circle id="ring-progress-arc" class="cycle-ring-progress" cx="130" cy="130" r="106" fill="none" stroke="#F43F5E" stroke-width="18" stroke-linecap="round" stroke-dasharray="666" stroke-dashoffset="666" />
              </svg>

              <!-- Konten Tengah Ring -->
              <div class="absolute inset-0 flex flex-col items-center justify-center text-center px-7">
                <span id="ring-sub-top" class="text-[11px] font-bold text-slate-400 uppercase tracking-wider">Siklus Berjalan</span>
                <div id="ring-main-day" class="text-3xl sm:text-4xl font-extrabold text-[#1E293B] tracking-tight my-1">
                  Hari ke-1
                </div>
                <p id="ring-countdown" class="text-xs sm:text-sm font-medium text-slate-600 leading-snug max-w-[180px]">
                  Haid berikutnya dalam 27 hari
                </p>
                <span id="ring-fertility-pill" class="mt-2.5 text-[11px] font-bold px-2.5 py-0.5 rounded-full bg-emerald-50 text-emerald-700 border border-emerald-200/80">
                  Peluang: Rendah
                </span>
              </div>
            </div>

            <!-- Legenda Mini Ring -->
            <div class="flex flex-wrap items-center justify-center gap-4 mt-3 text-xs text-slate-500">
              <span class="flex items-center gap-1.5"><span class="w-2.5 h-2.5 rounded-full bg-rose-300"></span>Hari Haid</span>
              <span class="flex items-center gap-1.5"><span class="w-2.5 h-2.5 rounded-full bg-emerald-300"></span>Masa Subur</span>
              <span class="flex items-center gap-1.5"><span id="ring-legend-active-dot" class="w-2.5 h-2.5 rounded-full bg-[#F43F5E]"></span>Posisi Hari Ini</span>
            </div>
          </div>

          <!-- Tombol Aksi Cepat -->
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 mt-4 pt-4 border-t border-rose-100/80 relative z-10">
            <button id="btn-quick-period" onclick="handleQuickPeriodAction()" class="min-h-[48px] px-4 py-3 rounded-2xl bg-[#F43F5E] hover:bg-rose-600 active:scale-[0.99] text-white font-bold text-sm shadow-sm transition-all flex items-center justify-center gap-2">
              <i id="btn-quick-period-icon" data-lucide="droplet" class="w-4 h-4"></i>
              <span id="btn-quick-period-text">Mulai Haid Hari Ini</span>
            </button>
            <button onclick="openLoggerForDate(getTodayISO())" class="min-h-[48px] px-4 py-3 rounded-2xl bg-[#8B5CF6] hover:bg-violet-600 active:scale-[0.99] text-white font-bold text-sm shadow-sm transition-all flex items-center justify-center gap-2">
              <i data-lucide="plus-circle" class="w-4 h-4"></i>
              <span>Catat Gejala Hari Ini</span>
            </button>
          </div>
        </div>

        <!-- Kolom Kanan: Ringkasan Prediksi Mendatang & Pelacak Hidrasi -->
        <div class="lg:col-span-5 flex flex-col gap-4">

          <!-- Kartu Ringkasan Prediksi Mendatang -->
          <div class="bg-white rounded-3xl border border-rose-100 shadow-card p-5 sm:p-6 space-y-3.5">
            <div class="flex items-center justify-between">
              <h2 class="font-bold text-[#1E293B] text-base flex items-center gap-2">
                <i data-lucide="calendar-heart" class="w-4 h-4 text-[#F43F5E]"></i>
                <span>Ringkasan Prediksi Mendatang</span>
              </h2>
              <span id="dash-cycle-meta" class="text-[11px] font-semibold text-slate-400">Siklus 28 hr</span>
            </div>

            <!-- 3 Kartu Tanggal Prediksi -->
            <div class="space-y-2.5">
              <!-- Perkiraan Haid Berikutnya -->
              <div class="p-3.5 rounded-2xl bg-rose-50/75 border border-rose-200/70 flex items-center justify-between gap-3">
                <div class="flex items-center gap-3">
                  <div class="w-9 h-9 rounded-xl bg-[#F43F5E] text-white flex items-center justify-center shrink-0">
                    <i data-lucide="droplets" class="w-4 h-4"></i>
                  </div>
                  <div>
                    <span class="text-[11px] font-bold text-rose-800 uppercase tracking-wide block">Perkiraan Haid Berikutnya</span>
                    <p id="dash-next-period-range" class="text-sm font-extrabold text-[#1E293B] mt-0.5">--</p>
                  </div>
                </div>
                <span id="dash-next-period-badge" class="text-[11px] font-bold px-2.5 py-1 rounded-full bg-white text-[#F43F5E] border border-rose-200 shrink-0">
                  --
                </span>
              </div>

              <!-- Awal Masa Subur -->
              <div class="p-3.5 rounded-2xl bg-emerald-50/75 border border-emerald-200/70 flex items-center justify-between gap-3">
                <div class="flex items-center gap-3">
                  <div class="w-9 h-9 rounded-xl bg-[#10B981] text-white flex items-center justify-center shrink-0">
                    <i data-lucide="sprout" class="w-4 h-4"></i>
                  </div>
                  <div>
                    <span class="text-[11px] font-bold text-emerald-800 uppercase tracking-wide block">Rentang Masa Subur</span>
                    <p id="dash-fertile-range" class="text-sm font-extrabold text-[#1E293B] mt-0.5">--</p>
                  </div>
                </div>
                <span id="dash-fertility-chance" class="text-[11px] font-bold px-2.5 py-1 rounded-full bg-white text-emerald-700 border border-emerald-200 shrink-0">
                  --
                </span>
              </div>

              <!-- Puncak Ovulasi -->
              <div class="p-3.5 rounded-2xl bg-violet-50/75 border border-violet-200/70 flex items-center justify-between gap-3">
                <div class="flex items-center gap-3">
                  <div class="w-9 h-9 rounded-xl bg-[#8B5CF6] text-white flex items-center justify-center shrink-0">
                    <i data-lucide="sparkles" class="w-4 h-4"></i>
                  </div>
                  <div>
                    <span class="text-[11px] font-bold text-violet-800 uppercase tracking-wide block">Puncak Ovulasi</span>
                    <p id="dash-ovulation-date" class="text-sm font-extrabold text-[#1E293B] mt-0.5">--</p>
                  </div>
                </div>
                <span class="text-[11px] font-bold px-2.5 py-1 rounded-full bg-white text-[#8B5CF6] border border-violet-200 shrink-0">
                  Hari Subur
                </span>
              </div>
            </div>
          </div>

          <!-- Pelacak Hidrasi Otomatis & Ringkasan Catatan Hari Ini -->
          <div class="bg-white rounded-3xl border border-rose-100 shadow-card p-5 sm:p-6 flex-1 flex flex-col justify-between space-y-4">
            <!-- Pelacak Hidrasi Otomatis dengan Progress Bar -->
            <div>
              <div class="flex items-center justify-between mb-2">
                <div class="flex items-center gap-2">
                  <div class="w-8 h-8 rounded-xl bg-sky-50 text-sky-600 flex items-center justify-center">
                    <i data-lucide="glass-water" class="w-4 h-4"></i>
                  </div>
                  <div>
                    <span class="text-xs font-extrabold text-[#1E293B] block">Pelacak Hidrasi Otomatis</span>
                    <span id="dash-water-label" class="text-[11px] text-slate-400">0 / 8 gelas (0.00 L)</span>
                  </div>
                </div>
                <div class="flex items-center gap-1.5">
                  <button onclick="adjustTodayWater(-1)" aria-label="Kurangi air" class="w-8 h-8 rounded-xl border border-slate-200 hover:bg-slate-100 flex items-center justify-center text-[#1E293B] font-bold transition">-</button>
                  <span id="dash-water-count" class="w-7 text-center font-extrabold text-sm text-sky-600">0</span>
                  <button onclick="adjustTodayWater(1)" aria-label="Tambah air" class="w-8 h-8 rounded-xl bg-sky-500 hover:bg-sky-600 text-white flex items-center justify-center font-bold transition">+</button>
                </div>
              </div>
              <!-- Progress Bar Hidrasi -->
              <div class="w-full h-2.5 bg-sky-100 rounded-full overflow-hidden">
                <div id="dash-water-bar" class="h-full bg-gradient-to-r from-sky-400 to-sky-600 rounded-full transition-all duration-300" style="width: 0%"></div>
              </div>
            </div>

            <!-- Ringkasan Log Hari Ini -->
            <div class="pt-3 border-t border-rose-100/80">
              <div class="flex items-center justify-between mb-2">
                <span class="text-xs font-bold text-slate-500 uppercase tracking-wider">Ringkasan Catatan Hari Ini</span>
                <button onclick="openLoggerForDate(getTodayISO())" class="text-xs font-bold text-[#8B5CF6] hover:text-violet-700">
                  Edit Catatan
                </button>
              </div>
              <div id="dash-today-summary" class="space-y-2 text-xs text-slate-600">
                <!-- Diisi dinamis oleh JS -->
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Wawasan & Rekomendasi Harian Otomatis -->
      <div class="bg-white rounded-3xl border border-rose-100 shadow-soft p-6 sm:p-8">
        <div class="flex flex-col md:flex-row md:items-center justify-between gap-4 pb-5 border-b border-rose-100/80">
          <div>
            <div class="flex items-center gap-2">
              <span id="insight-badge" class="px-3 py-1 rounded-full text-xs font-bold bg-rose-100 text-[#F43F5E]">Fase Aktif</span>
              <span class="text-xs text-slate-400 font-medium">Wawasan & Rekomendasi Harian Otomatis</span>
            </div>
            <h2 id="insight-title" class="text-xl font-extrabold text-[#1E293B] mt-1.5">Panduan Kesehatan Fase Siklus</h2>
          </div>

          <!-- Pemilih Pratinjau Fase -->
          <div class="flex flex-wrap items-center gap-1.5 bg-[#FFF8F9] p-1.5 rounded-2xl border border-rose-100">
            <button onclick="renderPhaseInsight('menstrual')" data-phase-tab="menstrual" class="phase-tab-btn px-3 py-1.5 rounded-xl text-xs font-semibold transition">Menstruasi</button>
            <button onclick="renderPhaseInsight('follicular')" data-phase-tab="follicular" class="phase-tab-btn px-3 py-1.5 rounded-xl text-xs font-semibold transition">Folikuler</button>
            <button onclick="renderPhaseInsight('ovulation')" data-phase-tab="ovulation" class="phase-tab-btn px-3 py-1.5 rounded-xl text-xs font-semibold transition">Ovulasi / Subur</button>
            <button onclick="renderPhaseInsight('luteal')" data-phase-tab="luteal" class="phase-tab-btn px-3 py-1.5 rounded-xl text-xs font-semibold transition">Luteal</button>
          </div>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-4 mt-6">
          <!-- Kondisi Hormon -->
          <div class="p-4 rounded-2xl bg-[#FFF8F9] border border-rose-100">
            <div class="w-9 h-9 rounded-xl bg-rose-100 text-[#F43F5E] flex items-center justify-center mb-3">
              <i data-lucide="activity" class="w-4 h-4"></i>
            </div>
            <h3 class="font-bold text-sm text-[#1E293B] mb-1.5">Kondisi Hormon</h3>
            <p id="insight-hormone" class="text-xs leading-relaxed text-slate-600">--</p>
          </div>

          <!-- Rekomendasi Nutrisi -->
          <div class="p-4 rounded-2xl bg-[#FFF8F9] border border-rose-100">
            <div class="w-9 h-9 rounded-xl bg-emerald-100 text-[#10B981] flex items-center justify-center mb-3">
              <i data-lucide="salad" class="w-4 h-4"></i>
            </div>
            <h3 class="font-bold text-sm text-[#1E293B] mb-1.5">Rekomendasi Nutrisi</h3>
            <p id="insight-nutrition" class="text-xs leading-relaxed text-slate-600">--</p>
          </div>

          <!-- Olahraga & Aktivitas -->
          <div class="p-4 rounded-2xl bg-[#FFF8F9] border border-rose-100">
            <div class="w-9 h-9 rounded-xl bg-violet-100 text-[#8B5CF6] flex items-center justify-center mb-3">
              <i data-lucide="heart-pulse" class="w-4 h-4"></i>
            </div>
            <h3 class="font-bold text-sm text-[#1E293B] mb-1.5">Olahraga & Aktivitas</h3>
            <p id="insight-exercise" class="text-xs leading-relaxed text-slate-600">--</p>
          </div>

          <!-- Perawatan Diri -->
          <div class="p-4 rounded-2xl bg-[#FFF8F9] border border-rose-100">
            <div class="w-9 h-9 rounded-xl bg-amber-100 text-amber-600 flex items-center justify-center mb-3">
              <i data-lucide="sparkles" class="w-4 h-4"></i>
            </div>
            <h3 class="font-bold text-sm text-[#1E293B] mb-1.5">Perawatan Diri</h3>
            <p id="insight-selfcare" class="text-xs leading-relaxed text-slate-600">--</p>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== TAB 2: KALENDER SIKLUS INTERAKTIF ==================== -->
    <section id="view-calendar" class="view-section hidden animate-fade-in space-y-5">
      <div class="bg-white rounded-3xl border border-rose-100 shadow-soft p-4 sm:p-7">
        <!-- Header Kalender -->
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 mb-6">
          <div>
            <h2 id="calendar-month-title" class="text-xl sm:text-2xl font-extrabold text-[#1E293B]">November 2026</h2>
            <p class="text-xs text-slate-500 mt-0.5">Klik tanggal mana pun untuk membuka pencatatan cepat</p>
          </div>

          <div class="flex items-center gap-2">
            <button onclick="changeCalendarMonth(-1)" aria-label="Bulan Sebelumnya" class="p-2.5 rounded-xl border border-rose-100 hover:bg-rose-50 text-[#1E293B] transition">
              <i data-lucide="chevron-left" class="w-4 h-4"></i>
            </button>
            <button onclick="jumpCalendarToday()" class="px-4 py-2 rounded-xl border border-rose-200 bg-rose-50/60 hover:bg-rose-100/70 text-xs font-bold text-[#F43F5E] transition">
              Hari Ini
            </button>
            <button onclick="changeCalendarMonth(1)" aria-label="Bulan Berikutnya" class="p-2.5 rounded-xl border border-rose-100 hover:bg-rose-50 text-[#1E293B] transition">
              <i data-lucide="chevron-right" class="w-4 h-4"></i>
            </button>
          </div>
        </div>

        <!-- Nama Hari (Senin - Minggu) -->
        <div class="grid grid-cols-7 gap-1 sm:gap-2 mb-2 text-center">
          <div class="text-xs font-bold text-slate-400 py-1">Sen</div>
          <div class="text-xs font-bold text-slate-400 py-1">Sel</div>
          <div class="text-xs font-bold text-slate-400 py-1">Rab</div>
          <div class="text-xs font-bold text-slate-400 py-1">Kam</div>
          <div class="text-xs font-bold text-slate-400 py-1">Jum</div>
          <div class="text-xs font-bold text-[#F43F5E] py-1">Sab</div>
          <div class="text-xs font-bold text-[#F43F5E] py-1">Min</div>
        </div>

        <!-- Grid Tanggal Kalender -->
        <div id="calendar-grid" class="grid grid-cols-7 gap-1 sm:gap-2">
          <!-- Diisi oleh JS -->
        </div>

        <!-- Legenda Kalender -->
        <div class="mt-6 pt-5 border-t border-rose-100/80 flex flex-wrap items-center gap-x-6 gap-y-2.5 text-xs text-slate-600">
          <div class="flex items-center gap-2">
            <span class="w-4 h-4 rounded-md bg-[#F43F5E] inline-flex items-center justify-center text-white">
              <svg class="w-2.5 h-2.5" viewBox="0 0 24 24" fill="currentColor"><path d="M12 2.69l5.66 5.66a8 8 0 1 1-11.31 0z"/></svg>
            </span>
            <span>Haid Tercatat (1–4 tetes aliran)</span>
          </div>
          <div class="flex items-center gap-2">
            <span class="w-4 h-4 rounded-md bg-rose-50 border-2 border-dashed border-[#F43F5E] inline-block"></span>
            <span>Prediksi Haid (3 Siklus Mendatang)</span>
          </div>
          <div class="flex items-center gap-2">
            <span class="w-4 h-4 rounded-md bg-emerald-50 border border-emerald-300 inline-block"></span>
            <span>Masa Subur</span>
          </div>
          <div class="flex items-center gap-2">
            <span class="w-4 h-4 rounded-md bg-[#10B981] text-white inline-flex items-center justify-center text-[10px]">✦</span>
            <span>Puncak Ovulasi</span>
          </div>
          <div class="flex items-center gap-2">
            <span class="w-2 h-2 rounded-full bg-[#8B5CF6] inline-block"></span>
            <span>Ada Catatan Harian</span>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== TAB 3: CATAT HARIAN (DAILY HEALTH & SYMPTOM LOG) ==================== -->
    <section id="view-logger" class="view-section hidden animate-fade-in space-y-6">
      <div class="bg-white rounded-3xl border border-rose-100 shadow-soft p-5 sm:p-8">
        <!-- Header Pemilih Tanggal -->
        <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-4 pb-6 border-b border-rose-100/80">
          <div>
            <div class="flex items-center gap-2">
              <h2 class="text-xl font-extrabold text-[#1E293B]">Catat Kesehatan & Gejala Harian</h2>
              <span class="text-[11px] font-bold px-2.5 py-0.5 rounded-full bg-emerald-50 text-emerald-700 border border-emerald-200/80">Auto-Save</span>
            </div>
            <p id="logger-cycle-context" class="text-xs font-semibold text-[#F43F5E] mt-1">Memuat konteks siklus...</p>
          </div>

          <div class="flex flex-wrap items-center gap-2 bg-[#FFF8F9] p-1.5 rounded-2xl border border-rose-100">
            <button onclick="shiftLoggerDate(-1)" aria-label="Tanggal Sebelumnya" class="p-2 rounded-xl hover:bg-white text-slate-600 transition">
              <i data-lucide="chevron-left" class="w-4 h-4"></i>
            </button>
            <input type="date" id="logger-date-input" onchange="loadLoggerDate(this.value)" class="bg-transparent text-sm font-bold text-[#1E293B] px-2 py-1 focus:outline-none" />
            <button onclick="shiftLoggerDate(1)" aria-label="Tanggal Berikutnya" class="p-2 rounded-xl hover:bg-white text-slate-600 transition">
              <i data-lucide="chevron-right" class="w-4 h-4"></i>
            </button>
            <button onclick="loadLoggerDate(addDaysISO(getTodayISO(), -1))" class="px-3 py-1.5 rounded-xl bg-white border border-rose-100 text-xs font-bold text-slate-700 hover:bg-rose-50 transition">
              Kemarin
            </button>
            <button onclick="loadLoggerDate(getTodayISO())" class="px-3 py-1.5 rounded-xl bg-[#F43F5E] text-xs font-bold text-white shadow-2xs hover:bg-rose-600 transition">
              Hari Ini
            </button>
          </div>
        </div>

        <div class="space-y-7 mt-6">
          <!-- 1. Intensitas Aliran Menstruasi -->
          <div>
            <div class="flex items-center justify-between mb-3">
              <label class="text-sm font-bold text-[#1E293B] flex items-center gap-2">
                <i data-lucide="droplets" class="w-4 h-4 text-[#F43F5E]"></i>
                <span>Intensitas Aliran Menstruasi</span>
              </label>
              <span class="text-[11px] text-slate-400">Otomatis tersinkron ke riwayat siklus</span>
            </div>
            <div id="logger-flow-options" class="grid grid-cols-2 sm:grid-cols-5 gap-2.5">
              <!-- Diisi oleh JS -->
            </div>
          </div>

          <!-- 2. Gejala Fisik (Multi-pilih berikon) -->
          <div>
            <div class="flex items-center justify-between mb-3">
              <label class="text-sm font-bold text-[#1E293B] flex items-center gap-2">
                <i data-lucide="stethoscope" class="w-4 h-4 text-[#F43F5E]"></i>
                <span>Gejala Fisik (Multi-pilih)</span>
              </label>
              <span id="logger-symptom-count" class="text-xs font-bold text-[#F43F5E] bg-rose-50 px-2.5 py-0.5 rounded-full">0 dipilih</span>
            </div>
            <div id="logger-symptoms-grid" class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-5 gap-2.5">
              <!-- Diisi oleh JS -->
            </div>
          </div>

          <!-- 3. Suasana Hati / Mood (Multi-pilih) -->
          <div>
            <div class="flex items-center justify-between mb-3">
              <label class="text-sm font-bold text-[#1E293B] flex items-center gap-2">
                <i data-lucide="smile-plus" class="w-4 h-4 text-[#8B5CF6]"></i>
                <span>Suasana Hati / Mood (Multi-pilih)</span>
              </label>
              <span id="logger-mood-count" class="text-xs font-bold text-[#8B5CF6] bg-violet-50 px-2.5 py-0.5 rounded-full">0 dipilih</span>
            </div>
            <div id="logger-moods-grid" class="grid grid-cols-2 sm:grid-cols-4 gap-2.5">
              <!-- Diisi oleh JS -->
            </div>
          </div>

          <!-- 4. Metrik Tubuh -->
          <div class="pt-2 border-t border-rose-100/80">
            <h3 class="text-sm font-bold text-[#1E293B] mb-4 flex items-center gap-2">
              <i data-lucide="activity" class="w-4 h-4 text-[#10B981]"></i>
              <span>Metrik Tubuh Harian</span>
            </h3>
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
              <!-- Suhu Basal Tubuh (BBT) -->
              <div class="p-4 rounded-2xl bg-[#FFF8F9] border border-rose-100">
                <label for="logger-bbt" class="text-xs font-bold text-slate-700 flex items-center gap-1.5 mb-2">
                  <i data-lucide="thermometer" class="w-3.5 h-3.5 text-[#F43F5E]"></i>
                  <span>Suhu Basal Tubuh / BBT (°C)</span>
                </label>
                <input type="number" id="logger-bbt" step="0.05" min="35.0" max="40.0" onchange="autoSaveLoggerInputs()" placeholder="Contoh: 36.55" class="w-full px-3 py-2 rounded-xl bg-white border border-rose-200/80 text-sm font-bold text-[#1E293B] focus:outline-none focus:border-[#F43F5E]" />
                <span class="text-[11px] text-slate-400 mt-1 block">Ukur saat bangun tidur</span>
              </div>

              <!-- Berat Badan -->
              <div class="p-4 rounded-2xl bg-[#FFF8F9] border border-rose-100">
                <label for="logger-weight" class="text-xs font-bold text-slate-700 flex items-center gap-1.5 mb-2">
                  <i data-lucide="scale" class="w-3.5 h-3.5 text-[#8B5CF6]"></i>
                  <span>Berat Badan (kg)</span>
                </label>
                <input type="number" id="logger-weight" step="0.1" min="25" max="200" onchange="autoSaveLoggerInputs()" placeholder="Contoh: 54.5" class="w-full px-3 py-2 rounded-xl bg-white border border-rose-200/80 text-sm font-bold text-[#1E293B] focus:outline-none focus:border-[#8B5CF6]" />
                <span class="text-[11px] text-slate-400 mt-1 block">Pantau perubahan alami</span>
              </div>

              <!-- Durasi Tidur -->
              <div class="p-4 rounded-2xl bg-[#FFF8F9] border border-rose-100">
                <label for="logger-sleep" class="text-xs font-bold text-slate-700 flex items-center gap-1.5 mb-2">
                  <i data-lucide="moon" class="w-3.5 h-3.5 text-indigo-500"></i>
                  <span>Durasi Tidur (jam)</span>
                </label>
                <input type="number" id="logger-sleep" step="0.5" min="0" max="24" onchange="autoSaveLoggerInputs()" placeholder="Contoh: 7.5" class="w-full px-3 py-2 rounded-xl bg-white border border-rose-200/80 text-sm font-bold text-[#1E293B] focus:outline-none focus:border-indigo-400" />
                <span class="text-[11px] text-slate-400 mt-1 block">Target ideal 7–9 jam</span>
              </div>

              <!-- Penghitung Gelas Air -->
              <div class="p-4 rounded-2xl bg-[#FFF8F9] border border-rose-100 flex flex-col justify-between">
                <label class="text-xs font-bold text-slate-700 flex items-center gap-1.5 mb-2">
                  <i data-lucide="glass-water" class="w-3.5 h-3.5 text-sky-500"></i>
                  <span>Penghitung Gelas Air</span>
                </label>
                <div class="flex items-center justify-between bg-white px-3 py-1.5 rounded-xl border border-rose-200/80">
                  <button type="button" onclick="adjustLoggerWater(-1)" class="w-8 h-8 rounded-lg bg-slate-100 hover:bg-slate-200 text-[#1E293B] font-bold flex items-center justify-center transition">-</button>
                  <div class="text-center">
                    <span id="logger-water-val" class="text-base font-extrabold text-sky-600">0</span>
                    <span class="text-xs text-slate-400 ml-0.5">gelas</span>
                  </div>
                  <button type="button" onclick="adjustLoggerWater(1)" class="w-8 h-8 rounded-lg bg-sky-500 hover:bg-sky-600 text-white font-bold flex items-center justify-center transition">+</button>
                </div>
                <span id="logger-water-liter" class="text-[11px] text-slate-400 mt-1 block">Setara ± 0.00 Liter</span>
              </div>
            </div>
          </div>

          <!-- 5. Catatan Pribadi -->
          <div>
            <label for="logger-notes" class="block text-sm font-bold text-[#1E293B] mb-2 flex items-center gap-2">
              <i data-lucide="book-open-text" class="w-4 h-4 text-[#8B5CF6]"></i>
              <span>Catatan Pribadi / Jurnal Harian</span>
            </label>
            <textarea id="logger-notes" rows="3" onchange="autoSaveLoggerInputs()" placeholder="Tuliskan kondisi tubuh, aktivitas, suplemen yang diminum, atau jurnal harianmu di sini (tersimpan otomatis)..." class="w-full p-3.5 rounded-2xl bg-[#FFF8F9] border border-rose-100 text-sm text-[#1E293B] placeholder:text-slate-400 focus:outline-none focus:bg-white focus:border-[#F43F5E] transition"></textarea>
          </div>

          <!-- Tombol Reset Isian Tanggal Ini -->
          <div class="flex flex-col sm:flex-row items-center justify-between gap-3 pt-2 border-t border-rose-100/70">
            <span class="text-xs text-slate-400 flex items-center gap-1.5">
              <i data-lucide="check-circle-2" class="w-4 h-4 text-[#10B981]"></i>
              <span>Semua perubahan pada halaman ini langsung tersimpan otomatis.</span>
            </span>
            <button type="button" onclick="clearCurrentLoggerForm()" class="w-full sm:w-auto px-4 py-2.5 rounded-xl border border-rose-200 hover:bg-rose-50 text-xs font-bold text-[#F43F5E] transition">
              Reset Catatan Tanggal Ini
            </button>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== TAB 4: ANALISIS & RIWAYAT SIKLUS ==================== -->
    <section id="view-analytics" class="view-section hidden animate-fade-in space-y-6">
      <!-- 3 Kartu Statistik Utama -->
      <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
        <div class="bg-white rounded-3xl border border-rose-100 shadow-card p-5">
          <div class="flex items-center justify-between mb-2">
            <span class="text-xs font-bold text-slate-400 uppercase tracking-wider">Rata-rata Panjang Siklus</span>
            <span class="w-9 h-9 rounded-xl bg-rose-50 text-[#F43F5E] flex items-center justify-center">
              <i data-lucide="repeat" class="w-4 h-4"></i>
            </span>
          </div>
          <div id="stat-avg-cycle" class="text-2xl sm:text-3xl font-extrabold text-[#1E293B]">28 Hari</div>
          <p class="text-xs text-slate-500 mt-1">Rentang normal medis: 21–35 hari</p>
        </div>

        <div class="bg-white rounded-3xl border border-rose-100 shadow-card p-5">
          <div class="flex items-center justify-between mb-2">
            <span class="text-xs font-bold text-slate-400 uppercase tracking-wider">Rata-rata Durasi Haid</span>
            <span class="w-9 h-9 rounded-xl bg-violet-50 text-[#8B5CF6] flex items-center justify-center">
              <i data-lucide="droplet" class="w-4 h-4"></i>
            </span>
          </div>
          <div id="stat-avg-period" class="text-2xl sm:text-3xl font-extrabold text-[#1E293B]">5 Hari</div>
          <p class="text-xs text-slate-500 mt-1">Rentang normal medis: 2–7 hari</p>
        </div>

        <div class="bg-white rounded-3xl border border-rose-100 shadow-card p-5">
          <div class="flex items-center justify-between mb-2">
            <span class="text-xs font-bold text-slate-400 uppercase tracking-wider">Status Keteraturan Siklus</span>
            <span class="w-9 h-9 rounded-xl bg-emerald-50 text-[#10B981] flex items-center justify-center">
              <i data-lucide="shield-check" class="w-4 h-4"></i>
            </span>
          </div>
          <div class="flex items-center gap-2">
            <span id="stat-regularity" class="text-2xl sm:text-3xl font-extrabold text-[#10B981]">Teratur</span>
          </div>
          <p id="stat-regularity-desc" class="text-xs text-slate-500 mt-1">Variasi antar siklus stabil (≤ 3 hari)</p>
        </div>
      </div>

      <!-- Grafik Chart.js -->
      <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
        <!-- Grafik 1: Tren Panjang Siklus -->
        <div class="bg-white rounded-3xl border border-rose-100 shadow-soft p-5 sm:p-6">
          <div class="flex items-center justify-between mb-4">
            <div>
              <h3 class="font-extrabold text-[#1E293B] text-base">Tren Panjang Siklus</h3>
              <p class="text-xs text-slate-400">Durasi setiap siklus dibandingkan garis rata-rata</p>
            </div>
            <span class="text-xs font-bold px-2.5 py-1 rounded-full bg-rose-50 text-[#F43F5E]">Riwayat</span>
          </div>
          <div class="relative h-64 w-full">
            <canvas id="cycleTrendChart"></canvas>
          </div>
        </div>

        <!-- Grafik 2: Frekuensi Gejala & Mood -->
        <div class="bg-white rounded-3xl border border-rose-100 shadow-soft p-5 sm:p-6">
          <div class="flex items-center justify-between mb-4">
            <div>
              <h3 class="font-extrabold text-[#1E293B] text-base">Frekuensi Gejala & Mood</h3>
              <p class="text-xs text-slate-400">Gejala & suasana hati paling sering muncul</p>
            </div>
            <span class="text-xs font-bold px-2.5 py-1 rounded-full bg-violet-50 text-[#8B5CF6]">Top 8</span>
          </div>
          <div class="relative h-64 w-full">
            <canvas id="symptomFreqChart"></canvas>
          </div>
        </div>
      </div>

      <!-- Riwayat Siklus Lengkap & Form Tambah Manual -->
      <div class="bg-white rounded-3xl border border-rose-100 shadow-soft p-5 sm:p-7">
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 pb-5 border-b border-rose-100/80">
          <div>
            <h3 class="font-extrabold text-lg text-[#1E293B]">Riwayat Siklus Lengkap</h3>
            <p class="text-xs text-slate-500 mt-0.5">Daftar tanggal mulai, tanggal selesai, durasi haid, dan panjang siklus</p>
          </div>
          <button onclick="toggleManualCycleForm()" class="px-4 py-2.5 rounded-2xl bg-[#F43F5E] hover:bg-rose-600 text-white text-xs font-bold shadow-2xs transition flex items-center justify-center gap-1.5 self-start sm:self-auto">
            <i data-lucide="plus" class="w-4 h-4"></i>
            <span>Tambah Riwayat Haid Manual</span>
          </button>
        </div>

        <!-- Form Tambah Riwayat Haid Manual (Collapsible) -->
        <div id="manual-cycle-form" class="hidden mt-5 p-4 sm:p-5 rounded-2xl bg-rose-50/70 border border-rose-200 animate-fade-in">
          <h4 class="text-sm font-extrabold text-[#1E293B] mb-3">Masukkan Riwayat Periode Haid Lama</h4>
          <div class="grid grid-cols-1 sm:grid-cols-3 gap-3 items-end">
            <div>
              <label for="manual-start-date" class="block text-xs font-bold text-slate-700 mb-1">Tanggal Mulai Haid</label>
              <input type="date" id="manual-start-date" class="w-full px-3 py-2 rounded-xl bg-white border border-rose-200 text-sm font-semibold text-[#1E293B] focus:outline-none focus:border-[#F43F5E]" />
            </div>
            <div>
              <label for="manual-end-date" class="block text-xs font-bold text-slate-700 mb-1">Tanggal Selesai Haid</label>
              <input type="date" id="manual-end-date" class="w-full px-3 py-2 rounded-xl bg-white border border-rose-200 text-sm font-semibold text-[#1E293B] focus:outline-none focus:border-[#F43F5E]" />
            </div>
            <div class="flex items-center gap-2">
              <button onclick="submitManualCycle()" class="flex-1 px-4 py-2.5 rounded-xl bg-[#F43F5E] hover:bg-rose-600 text-white text-xs font-bold transition">
                Simpan Riwayat
              </button>
              <button onclick="toggleManualCycleForm()" class="px-3 py-2.5 rounded-xl bg-white border border-rose-200 text-xs font-bold text-slate-600 hover:bg-slate-50">
                Batal
              </button>
            </div>
          </div>
        </div>

        <!-- Daftar / Tabel Riwayat Siklus -->
        <div id="cycle-history-list" class="mt-5 space-y-3">
          <!-- Diisi oleh JS -->
        </div>
      </div>
    </section>

    <!-- ==================== TAB 5: PENGATURAN & CADANGAN DATA ==================== -->
    <section id="view-settings" class="view-section hidden animate-fade-in space-y-6">
      <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
        <!-- Pengaturan Siklus & Preferensi -->
        <div class="bg-white rounded-3xl border border-rose-100 shadow-soft p-6 space-y-6">
          <div>
            <h2 class="text-lg font-extrabold text-[#1E293B] flex items-center gap-2">
              <i data-lucide="sliders-horizontal" class="w-5 h-5 text-[#F43F5E]"></i>
              <span>Pengaturan Siklus & Tampilan</span>
            </h2>
            <p class="text-xs text-slate-500 mt-1">Setiap perubahan langsung menghitung ulang prediksi siklus secara otomatis.</p>
          </div>

          <!-- Nama Panggilan -->
          <div>
            <label for="setting-username" class="block text-xs font-bold text-slate-700 mb-1.5">Nama Panggilan</label>
            <input type="text" id="setting-username" onchange="updateSettingsFromUI()" placeholder="Sahabat HaidKu" class="w-full px-3.5 py-2.5 rounded-xl bg-[#FFF8F9] border border-rose-100 text-sm font-semibold text-[#1E293B] focus:outline-none focus:bg-white focus:border-[#F43F5E]" />
          </div>

          <!-- Slider Panjang Siklus (21-45 hari) -->
          <div>
            <div class="flex items-center justify-between mb-1.5">
              <label for="setting-cycle-length" class="text-xs font-bold text-slate-700">Default Panjang Siklus</label>
              <span id="setting-cycle-length-val" class="text-sm font-extrabold text-[#F43F5E] bg-rose-50 px-2.5 py-0.5 rounded-lg">28 Hari</span>
            </div>
            <input type="range" id="setting-cycle-length" min="21" max="45" value="28" oninput="handleRealtimeSliderChange()" class="w-full" />
            <div class="flex justify-between text-[11px] text-slate-400 mt-1">
              <span>21 hari</span>
              <span>28 hari (umum)</span>
              <span>45 hari</span>
            </div>
          </div>

          <!-- Slider Durasi Haid (2-10 hari) -->
          <div>
            <div class="flex items-center justify-between mb-1.5">
              <label for="setting-period-length" class="text-xs font-bold text-slate-700">Default Durasi Haid</label>
              <span id="setting-period-length-val" class="text-sm font-extrabold text-[#8B5CF6] bg-violet-50 px-2.5 py-0.5 rounded-lg">5 Hari</span>
            </div>
            <input type="range" id="setting-period-length" min="2" max="10" value="5" oninput="handleRealtimeSliderChange()" class="w-full" />
            <div class="flex justify-between text-[11px] text-slate-400 mt-1">
              <span>2 hari</span>
              <span>5 hari (umum)</span>
              <span>10 hari</span>
            </div>
          </div>

          <!-- Toggle Prediksi Masa Subur & Ovulasi -->
          <div class="pt-3 border-t border-rose-100/80 space-y-4">
            <div class="flex items-center justify-between gap-4">
              <div>
                <span class="text-sm font-bold text-[#1E293B] block">Prediksi Masa Subur & Ovulasi</span>
                <span class="text-xs text-slate-500">Tampilkan sorotan emerald & puncak ovulasi pada kalender dan beranda</span>
              </div>
              <label class="relative inline-flex items-center cursor-pointer shrink-0">
                <input type="checkbox" id="setting-show-fertile" onchange="updateSettingsFromUI()" class="sr-only peer" checked />
                <div class="w-11 h-6 bg-slate-200 peer-focus:outline-none rounded-full peer peer-checked:after:translate-x-full peer-checked:after:border-white after:content-[''] after:absolute after:top-[2px] after:left-[2px] after:bg-white after:border-slate-300 after:border after:rounded-full after:h-5 after:w-5 after:transition-all peer-checked:bg-[#10B981]"></div>
              </label>
            </div>

            <!-- Toggle Banner Pengingat Cerdas -->
            <div class="flex items-center justify-between gap-4">
              <div>
                <span class="text-sm font-bold text-[#1E293B] block">Banner Pengingat Cerdas</span>
                <span class="text-xs text-slate-500">Tampilkan ringkasan status siklus otomatis di bagian atas Beranda</span>
              </div>
              <label class="relative inline-flex items-center cursor-pointer shrink-0">
                <input type="checkbox" id="setting-show-banner" onchange="updateSettingsFromUI()" class="sr-only peer" checked />
                <div class="w-11 h-6 bg-slate-200 peer-focus:outline-none rounded-full peer peer-checked:after:translate-x-full peer-checked:after:border-white after:content-[''] after:absolute after:top-[2px] after:left-[2px] after:bg-white after:border-slate-300 after:border after:rounded-full after:h-5 after:w-5 after:transition-all peer-checked:bg-[#8B5CF6]"></div>
              </label>
            </div>
          </div>
        </div>

        <!-- Manajemen Data (Ekspor, Impor, Simulasi, Reset) -->
        <div class="bg-white rounded-3xl border border-rose-100 shadow-soft p-6 flex flex-col justify-between space-y-6">
          <div class="space-y-4">
            <div>
              <h2 class="text-lg font-extrabold text-[#1E293B] flex items-center gap-2">
                <i data-lucide="database" class="w-5 h-5 text-[#8B5CF6]"></i>
                <span>Cadangan & Manajemen Data</span>
              </h2>
              <p class="text-xs text-slate-500 mt-1">Data tersimpan otomatis secara lokal di perangkatmu (<code class="text-[11px] bg-rose-50 text-[#F43F5E] px-1.5 py-0.5 rounded">haidku_app_data</code>).</p>
            </div>

            <!-- Ekspor & Impor JSON -->
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 pt-2">
              <button onclick="exportDataJSON()" class="p-4 rounded-2xl border border-rose-100 hover:border-[#8B5CF6] hover:bg-violet-50/40 text-left transition group">
                <div class="w-9 h-9 rounded-xl bg-violet-100 text-[#8B5CF6] flex items-center justify-center mb-2.5 group-hover:scale-105 transition-transform">
                  <i data-lucide="download" class="w-4 h-4"></i>
                </div>
                <span class="text-sm font-bold text-[#1E293B] block">Ekspor Backup JSON</span>
                <span class="text-xs text-slate-500 mt-0.5 block">Unduh <code class="text-[10px]">haidku-backup-YYYY-MM-DD.json</code></span>
              </button>

              <label class="p-4 rounded-2xl border border-rose-100 hover:border-[#10B981] hover:bg-emerald-50/40 text-left transition cursor-pointer group">
                <div class="w-9 h-9 rounded-xl bg-emerald-100 text-[#10B981] flex items-center justify-center mb-2.5 group-hover:scale-105 transition-transform">
                  <i data-lucide="upload" class="w-4 h-4"></i>
                </div>
                <span class="text-sm font-bold text-[#1E293B] block">Impor Data JSON</span>
                <span class="text-xs text-slate-500 mt-0.5 block">Pulihkan cadangan dari file JSON</span>
                <input type="file" id="import-json-input" accept=".json,application/json" onchange="importDataJSON(event)" class="hidden" />
              </label>
            </div>
          </div>

          <!-- Simulasi & Reset -->
          <div class="pt-4 border-t border-rose-100/80 space-y-3">
            <span class="text-xs font-bold uppercase tracking-wider text-slate-400 block">Simulasi & Pembersihan Data</span>
            <div class="flex flex-col sm:flex-row gap-3">
              <button onclick="confirmLoadSimulationData()" class="flex-1 px-4 py-3 rounded-2xl bg-violet-50 hover:bg-violet-100 text-[#8B5CF6] border border-violet-200/80 text-xs font-bold transition flex items-center justify-center gap-2">
                <i data-lucide="wand-2" class="w-4 h-4"></i>
                <span>Isi Data Simulasi</span>
              </button>
              <button onclick="confirmResetAllData()" class="flex-1 px-4 py-3 rounded-2xl bg-rose-50 hover:bg-rose-100 text-[#F43F5E] border border-rose-200/80 text-xs font-bold transition flex items-center justify-center gap-2">
                <i data-lucide="trash-2" class="w-4 h-4"></i>
                <span>Reset Semua Data</span>
              </button>
            </div>
          </div>
        </div>
      </div>

      <!-- Disclaimer Medis Informatif -->
      <div class="bg-white rounded-3xl border border-rose-100 p-5 sm:p-6 flex items-start gap-4 shadow-2xs">
        <div class="w-10 h-10 rounded-2xl bg-rose-50 text-[#F43F5E] flex items-center justify-center shrink-0 mt-0.5">
          <i data-lucide="shield-alert" class="w-5 h-5"></i>
        </div>
        <div class="space-y-1">
          <h3 class="text-sm font-extrabold text-[#1E293B]">Disclaimer Medis & Edukasi Kesehatan</h3>
          <p class="text-xs text-slate-600 leading-relaxed">
            Seluruh kalkulasi otomatis, perkiraan tanggal menstruasi berikutnya, rentang masa subur, hari puncak ovulasi, serta rekomendasi harian di aplikasi <strong>HaidKu</strong> bersifat informatif dan edukatif berdasarkan pola statistik siklus yang kamu catat. Hasil prediksi ini <strong>bukan merupakan diagnosis medis</strong> dan <strong>tidak dapat dijadikan acuan tunggal sebagai metode kontrasepsi alami</strong>. Apabila kamu mengalami keterlambatan haid berkepanjangan, nyeri panggul berat, perdarahan tidak biasa, atau perubahan siklus drastis, segera konsultasikan dengan dokter spesialis obstetri dan ginekologi (Sp.OG).
          </p>
        </div>
      </div>
    </section>

  </main>

  <!-- ==================== NAVIGASI BAWAH MOBILE ==================== -->
  <nav aria-label="Navigasi Mobile" class="md:hidden fixed bottom-0 inset-x-0 z-30 bg-white/95 backdrop-blur-md border-t border-rose-100 px-1 py-1.5 shadow-[0_-4px_16px_rgba(244,63,94,0.06)]">
    <div class="grid grid-cols-5 gap-1">
      <button data-nav="dashboard" onclick="switchTab('dashboard')" class="nav-btn-mobile flex flex-col items-center justify-center py-1.5 rounded-xl text-[11px] font-semibold transition">
        <i data-lucide="home" class="w-5 h-5 mb-0.5"></i>
        <span>Beranda</span>
      </button>
      <button data-nav="calendar" onclick="switchTab('calendar')" class="nav-btn-mobile flex flex-col items-center justify-center py-1.5 rounded-xl text-[11px] font-semibold transition">
        <i data-lucide="calendar-days" class="w-5 h-5 mb-0.5"></i>
        <span>Kalender</span>
      </button>
      <button data-nav="logger" onclick="switchTab('logger')" class="nav-btn-mobile flex flex-col items-center justify-center py-1.5 rounded-xl text-[11px] font-semibold transition">
        <i data-lucide="clipboard-pen-line" class="w-5 h-5 mb-0.5"></i>
        <span>Catat</span>
      </button>
      <button data-nav="analytics" onclick="switchTab('analytics')" class="nav-btn-mobile flex flex-col items-center justify-center py-1.5 rounded-xl text-[11px] font-semibold transition">
        <i data-lucide="bar-chart-3" class="w-5 h-5 mb-0.5"></i>
        <span>Analisis</span>
      </button>
      <button data-nav="settings" onclick="switchTab('settings')" class="nav-btn-mobile flex flex-col items-center justify-center py-1.5 rounded-xl text-[11px] font-semibold transition">
        <i data-lucide="settings" class="w-5 h-5 mb-0.5"></i>
        <span>Atur</span>
      </button>
    </div>
  </nav>

  <!-- ==================== MODAL PENCATATAN CEPAT KALENDER ==================== -->
  <div id="date-modal" class="fixed inset-0 z-50 hidden items-end sm:items-center justify-center bg-slate-900/40 backdrop-blur-xs p-0 sm:p-4">
    <div class="bg-white w-full sm:max-w-lg rounded-t-3xl sm:rounded-3xl border border-rose-100 shadow-2xl max-h-[90vh] flex flex-col overflow-hidden animate-fade-in">
      <!-- Header Modal -->
      <div class="px-5 py-4 border-b border-rose-100 flex items-center justify-between bg-[#FFF8F9]">
        <div>
          <span id="modal-date-badge" class="text-[11px] font-bold uppercase tracking-wider px-2.5 py-0.5 rounded-full bg-rose-100 text-[#F43F5E]">Fase Siklus</span>
          <h3 id="modal-date-title" class="text-base sm:text-lg font-extrabold text-[#1E293B] mt-1">Senin, 30 November 2026</h3>
        </div>
        <button onclick="closeDateModal()" aria-label="Tutup modal" class="w-9 h-9 rounded-full bg-white border border-rose-100 hover:bg-rose-50 flex items-center justify-center text-slate-600 transition">
          <i data-lucide="x" class="w-4 h-4"></i>
        </button>
      </div>

      <!-- Isi Modal -->
      <div class="p-5 overflow-y-auto space-y-5 flex-1">
        <!-- Aliran Haid -->
        <div>
          <label class="block text-xs font-bold text-slate-700 uppercase tracking-wider mb-2">Intensitas Aliran Menstruasi</label>
          <div id="modal-flow-options" class="grid grid-cols-3 sm:grid-cols-5 gap-2">
            <!-- Diisi JS -->
          </div>
        </div>

        <!-- Gejala Fisik -->
        <div>
          <label class="block text-xs font-bold text-slate-700 uppercase tracking-wider mb-2">Gejala Fisik</label>
          <div id="modal-symptoms-grid" class="flex flex-wrap gap-1.5">
            <!-- Diisi JS -->
          </div>
        </div>

        <!-- Mood -->
        <div>
          <label class="block text-xs font-bold text-slate-700 uppercase tracking-wider mb-2">Suasana Hati / Mood</label>
          <div id="modal-moods-grid" class="flex flex-wrap gap-1.5">
            <!-- Diisi JS -->
          </div>
        </div>

        <!-- BBT & Gelas Air -->
        <div class="grid grid-cols-2 gap-3">
          <div>
            <label for="modal-bbt" class="block text-xs font-bold text-slate-700 mb-1">Suhu Basal / BBT (°C)</label>
            <input type="number" id="modal-bbt" step="0.05" min="35" max="40" placeholder="36.50" class="w-full px-3 py-2 rounded-xl bg-[#FFF8F9] border border-rose-100 text-sm font-bold text-[#1E293B] focus:outline-none focus:border-[#F43F5E]" />
          </div>
          <div>
            <label for="modal-water" class="block text-xs font-bold text-slate-700 mb-1">Air Minum (Gelas)</label>
            <input type="number" id="modal-water" min="0" max="30" placeholder="0" class="w-full px-3 py-2 rounded-xl bg-[#FFF8F9] border border-rose-100 text-sm font-bold text-[#1E293B] focus:outline-none focus:border-sky-400" />
          </div>
        </div>

        <!-- Catatan Singkat -->
        <div>
          <label for="modal-notes" class="block text-xs font-bold text-slate-700 mb-1">Catatan Pribadi</label>
          <textarea id="modal-notes" rows="2" placeholder="Tambahkan catatan singkat..." class="w-full px-3 py-2 rounded-xl bg-[#FFF8F9] border border-rose-100 text-sm text-[#1E293B] focus:outline-none focus:border-[#F43F5E]"></textarea>
        </div>
      </div>

      <!-- Footer Modal -->
      <div class="px-5 py-3.5 border-t border-rose-100 bg-[#FFF8F9] flex items-center justify-between gap-2">
        <button onclick="jumpFromModalToFullLogger()" class="text-xs font-bold text-[#8B5CF6] hover:text-violet-700 underline underline-offset-2">
          Buka Form Lengkap
        </button>
        <div class="flex items-center gap-2">
          <button onclick="closeDateModal()" class="px-4 py-2 rounded-xl border border-rose-200 bg-white text-xs font-bold text-slate-600 hover:bg-slate-50">
            Batal
          </button>
          <button onclick="saveDateModal()" class="px-5 py-2 rounded-xl bg-[#F43F5E] hover:bg-rose-600 text-white text-xs font-bold shadow-xs transition">
            Simpan Otomatis
          </button>
        </div>
      </div>
    </div>
  </div>

  <!-- ==================== MODAL KONFIRMASI KUSTOM ==================== -->
  <div id="confirm-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/45 backdrop-blur-xs p-4">
    <div class="bg-white w-full max-w-sm rounded-3xl border border-rose-100 shadow-2xl p-6 animate-fade-in">
      <div id="confirm-icon-wrap" class="w-11 h-11 rounded-2xl bg-rose-100 text-[#F43F5E] flex items-center justify-center mb-4">
        <i data-lucide="alert-triangle" class="w-5 h-5"></i>
      </div>
      <h3 id="confirm-title" class="text-lg font-extrabold text-[#1E293B]">Konfirmasi Tindakan</h3>
      <p id="confirm-message" class="text-xs sm:text-sm text-slate-600 mt-1.5 leading-relaxed">Apakah kamu yakin ingin melanjutkan?</p>
      <div class="flex items-center justify-end gap-2.5 mt-6">
        <button onclick="closeConfirmModal()" class="px-4 py-2.5 rounded-xl border border-slate-200 hover:bg-slate-50 text-xs font-bold text-slate-600 transition">
          Batal
        </button>
        <button id="confirm-ok-btn" class="px-5 py-2.5 rounded-xl bg-[#F43F5E] hover:bg-rose-600 text-white text-xs font-bold shadow-xs transition">
          Ya, Lanjutkan
        </button>
      </div>
    </div>
  </div>

  <!-- ==================== TOAST NOTIFICATION CONTAINER ==================== -->
  <div id="toast-container" class="fixed top-20 right-4 z-50 flex flex-col gap-2 pointer-events-none max-w-xs w-full"></div>

  <!-- ==================== JAVASCRIPT MESIN OTOMATISASI HAIDKU ==================== -->
  <script>
    /* =========================================================================
       1. KONSTANTA & KAMUS KESEHATAN HAIDKU
       ========================================================================= */
    const STORAGE_KEY = 'haidku_app_data';

    const MONTH_NAMES_ID = [
      'Januari', 'Februari', 'Maret', 'April', 'Mei', 'Juni',
      'Juli', 'Agustus', 'September', 'Oktober', 'November', 'Desember'
    ];

    const DAY_NAMES_ID = [
      'Minggu', 'Senin', 'Selasa', 'Rabu', 'Kamis', 'Jumat', 'Sabtu'
    ];

    const FLOW_LEVELS = [
      { id: 'none', label: 'Tidak Ada', drops: 0, colorClass: 'border-slate-200 bg-slate-50/70 text-slate-600', activeClass: 'border-[#1E293B] bg-[#1E293B] text-white' },
      { id: 'spotting', label: 'Bercak', drops: 1, colorClass: 'border-rose-200 bg-rose-50/50 text-rose-700', activeClass: 'border-rose-400 bg-rose-400 text-white' },
      { id: 'light', label: 'Ringan', drops: 2, colorClass: 'border-rose-200 bg-rose-50/80 text-rose-700', activeClass: 'border-[#F43F5E] bg-[#F43F5E] text-white' },
      { id: 'medium', label: 'Sedang', drops: 3, colorClass: 'border-rose-300 bg-rose-100/70 text-rose-800', activeClass: 'border-rose-600 bg-rose-600 text-white' },
      { id: 'heavy', label: 'Deras', drops: 4, colorClass: 'border-rose-400 bg-rose-100 text-rose-900', activeClass: 'border-rose-700 bg-rose-700 text-white' },
    ];

    // 10 Gejala Fisik sesuai spesifikasi
    const PHYSICAL_SYMPTOMS = [
      { id: 'kram_perut', label: 'Kram Perut', icon: 'zap' },
      { id: 'sakit_kepala', label: 'Sakit Kepala', icon: 'brain' },
      { id: 'nyeri_payudara', label: 'Nyeri Payudara', icon: 'heart' },
      { id: 'kembung', label: 'Kembung', icon: 'wind' },
      { id: 'kelelahan', label: 'Kelelahan', icon: 'battery-low' },
      { id: 'jerawat', label: 'Jerawat', icon: 'sparkles' },
      { id: 'nyeri_punggung', label: 'Nyeri Punggung', icon: 'bone' },
      { id: 'mual', label: 'Mual', icon: 'frown' },
      { id: 'ngidam', label: 'Ngidam', icon: 'cookie' },
      { id: 'insomnia', label: 'Insomnia', icon: 'moon-star' },
    ];

    // 8 Suasana Hati / Mood sesuai spesifikasi
    const MOOD_OPTIONS = [
      { id: 'bahagia', label: 'Bahagia', emoji: '😊' },
      { id: 'tenang', label: 'Tenang', emoji: '😌' },
      { id: 'berenergi', label: 'Berenergi', emoji: '⚡' },
      { id: 'sensitif', label: 'Sensitif', emoji: '🥺' },
      { id: 'mudah_marah', label: 'Mudah Marah', emoji: '😤' },
      { id: 'cemas', label: 'Cemas', emoji: '😟' },
      { id: 'sedih', label: 'Sedih', emoji: '😢' },
      { id: 'lelah_mental', label: 'Lelah Mental', emoji: '🫠' },
    ];

    const PHASE_INSIGHTS = {
      menstrual: {
        name: 'Fase Menstruasi',
        badgeClass: 'bg-rose-100 text-[#F43F5E] border-rose-200',
        ringColor: '#F43F5E',
        glowClass: 'bg-rose-200/60',
        title: 'Panduan Kesehatan Fase Menstruasi',
        hormone: 'Kadar estrogen dan progesteron berada di titik terendah saat lapisan endometrium meluruh. Kontraksi ringan rahim dipicu oleh prostaglandin sehingga tubuh membutuhkan lebih banyak energi untuk pemulihan.',
        nutrition: 'Perbanyak asupan zat besi (bayam, daging tanpa lemak, kacang merah, hati ayam) bersama vitamin C agar penyerapan optimal. Seduhan jahe hangat membantu meredakan kram perut.',
        exercise: 'Pilih gerakan lembut berintensitas rendah seperti jalan santai, peregangan punggung bawah, atau yoga restoratif untuk melancarkan sirkulasi tanpa membebani tubuh.',
        selfcare: 'Gunakan kompres hangat di area perut bawah bila terasa nyeri, jaga hidrasi minimal 8 gelas air per hari, dan berikan waktu tidur berkualitas 7–9 jam.'
      },
      follicular: {
        name: 'Fase Folikuler',
        badgeClass: 'bg-violet-100 text-[#8B5CF6] border-violet-200',
        ringColor: '#8B5CF6',
        glowClass: 'bg-violet-200/60',
        title: 'Panduan Kesehatan Fase Folikuler',
        hormone: 'Hormon FSH merangsang pematangan folikel ovarium sementara estrogen meningkat bertahap. Stamina fisik, kejernihan berpikir, dan suasana hati umumnya membaik signifikan.',
        nutrition: 'Konsumsi sayuran hijau segar (brokoli, kale), protein tanpa lemak (telur, ikan, tahu/tempe), dan probiotik alami seperti yogurt untuk mendukung metabolisme estrogen.',
        exercise: 'Momentum terbaik untuk meningkatkan intensitas latihan! Cobalah jogging, bersepeda, latihan kekuatan otot, atau kelas kardio favoritmu.',
        selfcare: 'Manfaatkan lonjakan fokus dan kreativitas untuk menyusun rencana kerja, belajar keterampilan baru, dan beraktivitas sosial.'
      },
      ovulation: {
        name: 'Fase Ovulasi / Masa Subur',
        badgeClass: 'bg-emerald-100 text-[#10B981] border-emerald-200',
        ringColor: '#10B981',
        glowClass: 'bg-emerald-200/60',
        title: 'Panduan Kesehatan Fase Ovulasi & Masa Subur',
        hormone: 'Estrogen mencapai puncaknya dan memicu lonjakan hormon LH (Luteinizing Hormone) untuk melepaskan sel telur matang. Suhu basal tubuh (BBT) mulai naik tipis sesaat setelah ovulasi.',
        nutrition: 'Perkaya menu dengan antioksidan (buah beri, jeruk, tomat) dan asam lemak omega-3 (ikan kembung, salmon, chia seed) guna menunjang keseimbangan hormon reproduksi.',
        exercise: 'Energi fisik berada di puncak! Sangat cocok untuk latihan interval ringan (HIIT), pilates, renang, atau olahraga ketahanan.',
        selfcare: 'Amati tanda alami tubuh seperti cairan serviks yang bening elastis atau sensasi nyeri ringan di satu sisi perut bawah. Pastikan tubuh tetap terhidrasi baik.'
      },
      luteal: {
        name: 'Fase Luteal',
        badgeClass: 'bg-indigo-100 text-indigo-700 border-indigo-200',
        ringColor: '#6366F1',
        glowClass: 'bg-indigo-200/60',
        title: 'Panduan Kesehatan Fase Luteal (Pra-Menstruasi)',
        hormone: 'Progesteron mendominasi untuk menyiapkan dinding rahim lalu menurun menjelang haid jika tidak terjadi pembuahan. Fluktuasi ini sering memicu gejala PMS seperti kembung dan sensitif.',
        nutrition: 'Pilih karbohidrat kompleks (oatmeal, ubi, beras merah) untuk menjaga kestabilan gula darah dan emosi, serta makanan tinggi magnesium (pisang, alpukat, kacang almond).',
        exercise: 'Turunkan intensitas latihan secara bertahap ke olahraga moderat seperti jalan cepat, yoga vinyasa, atau peregangan untuk mencegah kelelahan.',
        selfcare: 'Batasi makanan tinggi garam dan kafein berlebih untuk mengurangi retensi cairan serta kecemasan. Luangkan waktu relaksasi atau menulis jurnal.'
      }
    };

    /* =========================================================================
       2. UTILITAS TANGGAL LOKAL (BEBAS PERGESERAN TIMEZONE)
       ========================================================================= */
    function getTodayISO() {
      return toISODate(new Date());
    }

    function toISODate(dateObj) {
      const y = dateObj.getFullYear();
      const m = String(dateObj.getMonth() + 1).padStart(2, '0');
      const d = String(dateObj.getDate()).padStart(2, '0');
      return `${y}-${m}-${d}`;
    }

    function parseISODate(isoStr) {
      const [y, m, d] = isoStr.split('-').map(Number);
      return new Date(y, m - 1, d, 12, 0, 0);
    }

    function addDaysISO(isoStr, days) {
      const dt = parseISODate(isoStr);
      dt.setDate(dt.getDate() + days);
      return toISODate(dt);
    }

    function diffDaysISO(startISO, endISO) {
      const d1 = parseISODate(startISO);
      const d2 = parseISODate(endISO);
      return Math.round((d2.getTime() - d1.getTime()) / (1000 * 60 * 60 * 24));
    }

    function formatIndonesianDate(isoStr, includeWeekday = false) {
      if (!isoStr) return '--';
      const dt = parseISODate(isoStr);
      const dayNum = dt.getDate();
      const monthName = MONTH_NAMES_ID[dt.getMonth()];
      const year = dt.getFullYear();
      if (includeWeekday) {
        const weekday = DAY_NAMES_ID[dt.getDay()];
        return `${weekday}, ${dayNum} ${monthName} ${year}`;
      }
      return `${dayNum} ${monthName} ${year}`;
    }

    function formatShortDate(isoStr) {
      if (!isoStr) return '--';
      const dt = parseISODate(isoStr);
      return `${dt.getDate()} ${MONTH_NAMES_ID[dt.getMonth()].slice(0, 3)}`;
    }

    /* =========================================================================
       3. STATE APLIKASI & PENYIMPANAN OTOMATIS (LOCALSTORAGE)
       ========================================================================= */
    let appState = {
      settings: {
        userName: 'Sahabat HaidKu',
        defaultCycleLength: 28,
        defaultPeriodLength: 5,
        showFertile: true,
        showSmartBanner: true,
      },
      cycles: [],
      dailyLogs: {},
    };

    let activeTab = 'dashboard';
    let calendarViewYear = new Date().getFullYear();
    let calendarViewMonth = new Date().getMonth();
    let loggerSelectedDate = getTodayISO();
    let loggerDraft = createEmptyLog();
    let modalSelectedDate = null;
    let modalDraft = createEmptyLog();
    let confirmCallback = null;

    let cycleTrendChartInstance = null;
    let symptomFreqChartInstance = null;

    function createEmptyLog() {
      return {
        flow: 'none',
        symptoms: [],
        moods: [],
        bbt: null,
        weight: null,
        sleep: null,
        water: 0,
        notes: ''
      };
    }

    /**
     * Inisialisasi data simulasi realistis (3 siklus sebelumnya + siklus berjalan saat ini)
     * lengkap dengan gejala, mood, dan suhu basal tubuh (BBT).
     */
    function buildRealisticSeedData() {
      const today = getTodayISO();
      // Siklus aktif dimulai 12 hari lalu -> Hari ini adalah Hari ke-13 (memasuki masa subur)
      const c4Start = addDaysISO(today, -12);
      const c3Start = addDaysISO(c4Start, -28); // siklus 3: 28 hari
      const c2Start = addDaysISO(c3Start, -29); // siklus 2: 29 hari
      const c1Start = addDaysISO(c2Start, -28); // siklus 1: 28 hari

      const cycles = [
        { id: 'cyc_seed_1', startDate: c1Start, endDate: addDaysISO(c1Start, 4), endedManually: true },
        { id: 'cyc_seed_2', startDate: c2Start, endDate: addDaysISO(c2Start, 4), endedManually: true },
        { id: 'cyc_seed_3', startDate: c3Start, endDate: addDaysISO(c3Start, 3), endedManually: true },
        { id: 'cyc_seed_4', startDate: c4Start, endDate: addDaysISO(c4Start, 4), endedManually: true },
      ];

      const dailyLogs = {};
      const flowPattern5 = ['medium', 'heavy', 'medium', 'light', 'spotting'];
      const flowPattern4 = ['medium', 'heavy', 'light', 'spotting'];

      cycles.forEach((cyc, idx) => {
        const pattern = idx === 2 ? flowPattern4 : flowPattern5;
        pattern.forEach((flowVal, dIdx) => {
          const dISO = addDaysISO(cyc.startDate, dIdx);
          dailyLogs[dISO] = {
            flow: flowVal,
            symptoms: dIdx === 0 ? ['kram_perut', 'kelelahan'] : dIdx === 1 ? ['kram_perut', 'nyeri_punggung', 'kembung'] : dIdx === 2 ? ['kelelahan'] : [],
            moods: dIdx === 0 ? ['sensitif', 'lelah_mental'] : dIdx === 1 ? ['mudah_marah'] : ['tenang'],
            bbt: Number((36.32 + dIdx * 0.04).toFixed(2)),
            weight: Number((54.6 - dIdx * 0.1).toFixed(1)),
            sleep: dIdx < 2 ? 7.0 : 7.5,
            water: 7 + (dIdx % 2),
            notes: dIdx === 0 ? 'Hari pertama haid, kompres hangat & teh jahe sangat membantu.' : ''
          };
        });

        // Catatan fase ovulasi pada siklus lampau
        const ovuDay = addDaysISO(cyc.startDate, 13);
        if (ovuDay < today) {
          dailyLogs[ovuDay] = {
            flow: 'none',
            symptoms: [],
            moods: ['berenergi', 'bahagia'],
            bbt: 36.75,
            weight: 54.0,
            sleep: 8.0,
            water: 8,
            notes: 'Puncak masa subur, stamina prima dan suasana hati sangat positif.'
          };
        }

        // Catatan fase luteal / PMS pada siklus lampau
        const pmsDay = addDaysISO(cyc.startDate, 24);
        if (pmsDay < today) {
          dailyLogs[pmsDay] = {
            flow: 'none',
            symptoms: ['nyeri_payudara', 'jerawat', 'ngidam'],
            moods: ['sensitif', 'cemas'],
            bbt: 36.80,
            weight: 54.7,
            sleep: 6.5,
            water: 6,
            notes: 'Tanda pra-menstruasi mulai terasa, kurangi makanan manis & kafein.'
          };
        }
      });

      const yesterday = addDaysISO(today, -1);
      dailyLogs[yesterday] = {
        flow: 'none',
        symptoms: [],
        moods: ['tenang', 'bahagia'],
        bbt: 36.45,
        weight: 54.1,
        sleep: 7.5,
        water: 8,
        notes: 'Yoga pagi 30 menit, tubuh terasa segar dan ringan.'
      };

      dailyLogs[today] = {
        flow: 'none',
        symptoms: [],
        moods: ['berenergi', 'bahagia'],
        bbt: 36.50,
        weight: 54.0,
        sleep: 8.0,
        water: 6,
        notes: 'Memasuki masa subur, kondisi tubuh bugar.'
      };

      return {
        settings: {
          userName: 'Sahabat HaidKu',
          defaultCycleLength: 28,
          defaultPeriodLength: 5,
          showFertile: true,
          showSmartBanner: true,
        },
        cycles,
        dailyLogs,
      };
    }

    function loadState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (raw) {
          const parsed = JSON.parse(raw);
          if (parsed && typeof parsed === 'object') {
            appState = {
              settings: { ...appState.settings, ...(parsed.settings || {}) },
              cycles: Array.isArray(parsed.cycles) ? parsed.cycles : [],
              dailyLogs: parsed.dailyLogs && typeof parsed.dailyLogs === 'object' ? parsed.dailyLogs : {},
            };
            sortCyclesAscending();
            return;
          }
        }
      } catch (err) {
        console.error('Gagal memuat data HaidKu:', err);
      }
      // Jika kosong, isi otomatis 3 siklus realistis + siklus aktif
      appState = buildRealisticSeedData();
      saveState(false);
    }

    function saveState(notifyAutoSave = true) {
      try {
        sortCyclesAscending();
        localStorage.setItem(STORAGE_KEY, JSON.stringify(appState));
        if (notifyAutoSave) {
          showToast('Tersimpan otomatis', 'autosave');
        }
      } catch (err) {
        console.error('Gagal menyimpan data HaidKu:', err);
        showToast('Gagal menyimpan otomatis ke browser.', 'error');
      }
    }

    function sortCyclesAscending() {
      appState.cycles.sort((a, b) => a.startDate.localeCompare(b.startDate));
    }

    /**
     * Sinkronisasi otomatis antara catatan aliran haid harian dan daftar siklus
     */
    function syncCycleWithFlowLog(dateISO, flowValue) {
      sortCyclesAscending();
      const hasFlow = flowValue && flowValue !== 'none';

      if (hasFlow) {
        let matchedCycle = null;
        for (const cyc of appState.cycles) {
          const endRef = cyc.endDate || cyc.startDate;
          if (dateISO >= addDaysISO(cyc.startDate, -3) && dateISO <= addDaysISO(endRef, 4)) {
            matchedCycle = cyc;
            break;
          }
        }

        if (matchedCycle) {
          if (dateISO < matchedCycle.startDate) {
            matchedCycle.startDate = dateISO;
          }
          if (!matchedCycle.endDate || dateISO > matchedCycle.endDate) {
            matchedCycle.endDate = dateISO;
          }
          if (dateISO === getTodayISO()) {
            matchedCycle.endedManually = false;
          }
        } else {
          appState.cycles.push({
            id: 'cyc_' + Date.now() + '_' + Math.random().toString(36).slice(2, 6),
            startDate: dateISO,
            endDate: dateISO,
            endedManually: dateISO < getTodayISO(),
          });
        }
        sortCyclesAscending();
      } else {
        for (let i = appState.cycles.length - 1; i >= 0; i--) {
          const cyc = appState.cycles[i];
          const endRef = cyc.endDate || cyc.startDate;
          if (dateISO >= cyc.startDate && dateISO <= endRef) {
            const activeFlowDates = [];
            let cursor = cyc.startDate;
            while (cursor <= endRef) {
              const lg = appState.dailyLogs[cursor];
              if (lg && lg.flow && lg.flow !== 'none') {
                activeFlowDates.push(cursor);
              }
              cursor = addDaysISO(cursor, 1);
            }

            if (activeFlowDates.length === 0) {
              appState.cycles.splice(i, 1);
            } else {
              cyc.startDate = activeFlowDates[0];
              cyc.endDate = activeFlowDates[activeFlowDates.length - 1];
            }
          }
        }
      }
    }

    /* =========================================================================
       4. MESIN OTOMATISASI SIKLUS (AUTOMATED CYCLE ENGINE)
       ========================================================================= */
    function analyzeCycles() {
      sortCyclesAscending();
      const cycles = appState.cycles;
      const defaultCycleLen = Number(appState.settings.defaultCycleLength) || 28;
      const defaultPeriodLen = Number(appState.settings.defaultPeriodLength) || 5;

      // Hitung panjang siklus dari riwayat tanggal mulai berturut-turut
      const cycleLengths = [];
      for (let i = 1; i < cycles.length; i++) {
        const len = diffDaysISO(cycles[i - 1].startDate, cycles[i].startDate);
        if (len >= 15 && len <= 65) {
          cycleLengths.push(len);
        }
      }

      // Hitung durasi haid dari tanggal mulai dan selesai
      const periodLengths = cycles.map((c) => {
        if (c.endDate && c.endDate >= c.startDate) {
          return diffDaysISO(c.startDate, c.endDate) + 1;
        }
        return defaultPeriodLen;
      });

      const avgCycleLength = cycleLengths.length > 0
        ? Math.round(cycleLengths.reduce((sum, v) => sum + v, 0) / cycleLengths.length)
        : defaultCycleLen;

      const avgPeriodLength = periodLengths.length > 0
        ? Math.round(periodLengths.reduce((sum, v) => sum + v, 0) / periodLengths.length)
        : defaultPeriodLen;

      // Deteksi keteraturan otomatis: Teratur, Sedikit Bervariasi, Tidak Teratur
      let regularityStatus = 'Teratur';
      let regularityTone = 'emerald';
      let regularityDiff = 0;

      if (cycleLengths.length >= 2) {
        const minL = Math.min(...cycleLengths);
        const maxL = Math.max(...cycleLengths);
        regularityDiff = maxL - minL;
        if (regularityDiff <= 3) {
          regularityStatus = 'Teratur';
          regularityTone = 'emerald';
        } else if (regularityDiff <= 7) {
          regularityStatus = 'Sedikit Bervariasi';
          regularityTone = 'amber';
        } else {
          regularityStatus = 'Tidak Teratur';
          regularityTone = 'rose';
        }
      }

      const today = getTodayISO();
      const latestCycle = cycles.length > 0 ? cycles[cycles.length - 1] : null;

      if (!latestCycle) {
        return {
          hasData: false,
          avgCycleLength,
          avgPeriodLength,
          regularityStatus,
          regularityTone,
          regularityDiff,
          cycleLengths,
          currentCycleDay: null,
          phaseKey: 'follicular',
          pregnancyChance: 'Rendah',
          nextPeriodStart: null,
          nextPeriodEnd: null,
          daysUntilNextPeriod: null,
          ovulationDate: null,
          fertileStart: null,
          fertileEnd: null,
          futureCycles: [],
          isCurrentlyOnPeriod: false,
        };
      }

      const currentCycleDay = diffDaysISO(latestCycle.startDate, today) + 1;

      // Prediksi 3 siklus berikutnya secara otomatis
      // Rumus: Puncak Ovulasi = perkiraan haid berikutnya - 14 hari
      // Rentang Masa Subur = hari ovulasi - 5 hingga hari ovulasi + 1
      const futureCycles = [];
      for (let step = 1; step <= 3; step++) {
        const pStart = addDaysISO(latestCycle.startDate, step * avgCycleLength);
        const pEnd = addDaysISO(pStart, avgPeriodLength - 1);
        const ovu = addDaysISO(pStart, -14);
        const fStart = addDaysISO(ovu, -5);
        const fEnd = addDaysISO(ovu, 1);
        futureCycles.push({
          step,
          periodStart: pStart,
          periodEnd: pEnd,
          ovulationDate: ovu,
          fertileStart: fStart,
          fertileEnd: fEnd,
        });
      }

      const nextCycle = futureCycles[0];
      const nextPeriodStart = nextCycle.periodStart;
      const nextPeriodEnd = nextCycle.periodEnd;
      const ovulationDate = nextCycle.ovulationDate;
      const fertileStart = nextCycle.fertileStart;
      const fertileEnd = nextCycle.fertileEnd;
      const daysUntilNextPeriod = diffDaysISO(today, nextPeriodStart);

      // Cek status haid aktif hari ini
      const todayLog = appState.dailyLogs[today];
      const hasFlowToday = Boolean(todayLog && todayLog.flow && todayLog.flow !== 'none');
      const withinOpenPeriod = !latestCycle.endedManually &&
        today >= latestCycle.startDate &&
        today <= (latestCycle.endDate || addDaysISO(latestCycle.startDate, avgPeriodLength - 1));
      const isCurrentlyOnPeriod = hasFlowToday || withinOpenPeriod;

      // Tentukan Fase Saat Ini & Tingkat Peluang Kehamilan (Rendah, Sedang, Tinggi)
      let phaseKey = 'follicular';
      let pregnancyChance = 'Rendah';

      if (isCurrentlyOnPeriod || (currentCycleDay >= 1 && currentCycleDay <= avgPeriodLength && !latestCycle.endedManually)) {
        phaseKey = 'menstrual';
        pregnancyChance = 'Rendah';
      } else if (today >= fertileStart && today <= fertileEnd) {
        phaseKey = 'ovulation';
        // Puncak tinggi pada H-2 s.d. hari ovulasi, sedang di tepi masa subur
        const distToOvu = Math.abs(diffDaysISO(today, ovulationDate));
        pregnancyChance = distToOvu <= 2 ? 'Tinggi' : 'Sedang';
      } else if (today < fertileStart) {
        phaseKey = 'follicular';
        const daysToFertile = diffDaysISO(today, fertileStart);
        pregnancyChance = daysToFertile <= 2 ? 'Sedang' : 'Rendah';
      } else {
        phaseKey = 'luteal';
        pregnancyChance = 'Rendah';
      }

      return {
        hasData: true,
        latestCycle,
        avgCycleLength,
        avgPeriodLength,
        regularityStatus,
        regularityTone,
        regularityDiff,
        cycleLengths,
        currentCycleDay,
        phaseKey,
        pregnancyChance,
        nextPeriodStart,
        nextPeriodEnd,
        daysUntilNextPeriod,
        ovulationDate,
        fertileStart,
        fertileEnd,
        futureCycles,
        isCurrentlyOnPeriod,
      };
    }

    /**
     * Klasifikasi tanggal untuk Kalender & Modal Pencatatan Cepat
     */
    function getDateClassification(dateISO, analysis) {
      const log = appState.dailyLogs[dateISO] || null;
      const loggedFlow = log && log.flow && log.flow !== 'none' ? log.flow : null;

      let isRecordedPeriod = Boolean(loggedFlow);
      for (const cyc of appState.cycles) {
        const endRef = cyc.endDate || cyc.startDate;
        if (dateISO >= cyc.startDate && dateISO <= endRef) {
          isRecordedPeriod = true;
          break;
        }
      }

      let isPredictedPeriod = false;
      let isFertile = false;
      let isOvulation = false;
      let cycleDayNumber = null;

      if (analysis.hasData) {
        for (let i = appState.cycles.length - 1; i >= 0; i--) {
          if (dateISO >= appState.cycles[i].startDate) {
            cycleDayNumber = diffDaysISO(appState.cycles[i].startDate, dateISO) + 1;
            break;
          }
        }

        // Cek 3 siklus prediksi mendatang (serta siklus aktif untuk masa subur)
        const baseStart = analysis.latestCycle.startDate;
        for (let step = 1; step <= 3; step++) {
          const pStart = addDaysISO(baseStart, step * analysis.avgCycleLength);
          const pEnd = addDaysISO(pStart, analysis.avgPeriodLength - 1);

          if (!isRecordedPeriod && dateISO >= pStart && dateISO <= pEnd) {
            isPredictedPeriod = true;
          }

          if (appState.settings.showFertile) {
            const ovu = addDaysISO(pStart, -14);
            const fStart = addDaysISO(ovu, -5);
            const fEnd = addDaysISO(ovu, 1);

            if (dateISO === ovu) {
              isOvulation = true;
            }
            if (dateISO >= fStart && dateISO <= fEnd) {
              isFertile = true;
            }
          }
        }
      }

      const hasDailyEntry = Boolean(
        log && (
          (log.symptoms && log.symptoms.length > 0) ||
          (log.moods && log.moods.length > 0) ||
          log.bbt ||
          log.weight ||
          (log.notes && log.notes.trim().length > 0)
        )
      );

      return {
        dateISO,
        log,
        loggedFlow,
        isRecordedPeriod,
        isPredictedPeriod,
        isFertile,
        isOvulation,
        hasDailyEntry,
        cycleDayNumber,
      };
    }

    /* =========================================================================
       5. NAVIGASI TAB, TOAST OTOMATIS & MODAL KONFIRMASI
       ========================================================================= */
    function switchTab(tabName) {
      activeTab = tabName;

      document.querySelectorAll('.view-section').forEach((sec) => {
        sec.classList.add('hidden');
      });
      const target = document.getElementById(`view-${tabName}`);
      if (target) {
        target.classList.remove('hidden');
      }

      // Desktop nav styling
      document.querySelectorAll('.nav-btn').forEach((btn) => {
        const isActive = btn.getAttribute('data-nav') === tabName;
        if (isActive) {
          btn.className = 'nav-btn px-3.5 py-2 rounded-xl text-sm font-bold transition-all flex items-center gap-2 bg-[#FFF8F9] text-[#F43F5E] shadow-2xs border border-rose-200/70';
        } else {
          btn.className = 'nav-btn px-3.5 py-2 rounded-xl text-sm font-semibold transition-all flex items-center gap-2 text-slate-600 hover:text-[#1E293B]';
        }
      });

      // Mobile nav styling
      document.querySelectorAll('.nav-btn-mobile').forEach((btn) => {
        const isActive = btn.getAttribute('data-nav') === tabName;
        if (isActive) {
          btn.className = 'nav-btn-mobile flex flex-col items-center justify-center py-1.5 rounded-xl text-[11px] font-bold transition text-[#F43F5E] bg-rose-50';
        } else {
          btn.className = 'nav-btn-mobile flex flex-col items-center justify-center py-1.5 rounded-xl text-[11px] font-semibold transition text-slate-500 hover:text-[#1E293B]';
        }
      });

      if (tabName === 'dashboard') renderDashboard();
      if (tabName === 'calendar') renderCalendar();
      if (tabName === 'logger') loadLoggerDate(loggerSelectedDate);
      if (tabName === 'analytics') renderAnalytics();
      if (tabName === 'settings') renderSettings();

      lucide.createIcons();
    }

    let toastDebounceTimer = null;
    function showToast(message, type = 'success') {
      const container = document.getElementById('toast-container');

      // Hindari penumpukan toast "Tersimpan otomatis" yang berulang cepat
      if (type === 'autosave') {
        const existingAuto = container.querySelector('[data-toast-autosave="true"]');
        if (existingAuto) {
          clearTimeout(toastDebounceTimer);
          toastDebounceTimer = setTimeout(() => existingAuto.remove(), 2200);
          return;
        }
      }

      const toast = document.createElement('div');
      if (type === 'autosave') {
        toast.setAttribute('data-toast-autosave', 'true');
      }

      const styles = {
        autosave: 'bg-[#1E293B] text-white border-slate-700',
        success: 'bg-[#10B981] text-white border-emerald-600',
        info: 'bg-[#8B5CF6] text-white border-violet-600',
        error: 'bg-[#F43F5E] text-white border-rose-600',
      };
      const icons = {
        autosave: 'cloud-check',
        success: 'check-circle-2',
        info: 'info',
        error: 'alert-circle',
      };

      toast.className = `pointer-events-auto flex items-center gap-2.5 px-4 py-3 rounded-2xl border shadow-lg text-xs font-bold animate-fade-in ${styles[type] || styles.autosave}`;
      toast.innerHTML = `
        <i data-lucide="${icons[type] || 'check-circle-2'}" class="w-4 h-4 shrink-0"></i>
        <span class="leading-snug">${message}</span>
      `;
      container.appendChild(toast);
      lucide.createIcons();

      const duration = type === 'autosave' ? 2200 : 3200;
      const removeFn = () => {
        toast.style.opacity = '0';
        toast.style.transform = 'translateY(-6px)';
        toast.style.transition = 'all 0.22s ease';
        setTimeout(() => toast.remove(), 240);
      };

      if (type === 'autosave') {
        toastDebounceTimer = setTimeout(removeFn, duration);
      } else {
        setTimeout(removeFn, duration);
      }
    }

    function openConfirmModal({ title, message, confirmText = 'Ya, Lanjutkan', isDanger = true, onConfirm }) {
      document.getElementById('confirm-title').textContent = title;
      document.getElementById('confirm-message').textContent = message;
      const okBtn = document.getElementById('confirm-ok-btn');
      const iconWrap = document.getElementById('confirm-icon-wrap');

      okBtn.textContent = confirmText;
      if (isDanger) {
        okBtn.className = 'px-5 py-2.5 rounded-xl bg-[#F43F5E] hover:bg-rose-600 text-white text-xs font-bold shadow-xs transition';
        iconWrap.className = 'w-11 h-11 rounded-2xl bg-rose-100 text-[#F43F5E] flex items-center justify-center mb-4';
      } else {
        okBtn.className = 'px-5 py-2.5 rounded-xl bg-[#8B5CF6] hover:bg-violet-600 text-white text-xs font-bold shadow-xs transition';
        iconWrap.className = 'w-11 h-11 rounded-2xl bg-violet-100 text-[#8B5CF6] flex items-center justify-center mb-4';
      }

      confirmCallback = onConfirm;
      okBtn.onclick = () => {
        closeConfirmModal();
        if (typeof confirmCallback === 'function') confirmCallback();
      };

      const modal = document.getElementById('confirm-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
      lucide.createIcons();
    }

    function closeConfirmModal() {
      const modal = document.getElementById('confirm-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
      confirmCallback = null;
    }

    /* =========================================================================
       6. RENDER TAB 1: BERANDA (DASHBOARD OTOMATIS)
       ========================================================================= */
    function renderDashboard() {
      const analysis = analyzeCycles();
      const today = getTodayISO();
      const userName = appState.settings.userName || 'Sahabat HaidKu';
      document.getElementById('dash-greeting').textContent = `Halo, ${userName}`;

      // Banner Peringatan & Status Pintar
      const bannerEl = document.getElementById('smart-status-banner');
      if (appState.settings.showSmartBanner) {
        bannerEl.classList.remove('hidden');
        bannerEl.classList.add('flex');
        updateSmartStatusBanner(analysis, today);
      } else {
        bannerEl.classList.add('hidden');
        bannerEl.classList.remove('flex');
      }

      const phaseInfo = PHASE_INSIGHTS[analysis.phaseKey] || PHASE_INSIGHTS.follicular;
      const phasePill = document.getElementById('dash-phase-pill');
      phasePill.textContent = phaseInfo.name;
      phasePill.className = `px-3.5 py-1.5 rounded-full text-xs font-bold border ${phaseInfo.badgeClass}`;

      document.getElementById('dashboard-glow').className = `absolute -top-24 -right-24 w-64 h-64 rounded-full blur-3xl pointer-events-none transition-colors duration-500 ${phaseInfo.glowClass}`;

      // SVG Circular Progress Ring (r = 106 -> keliling = 2 * PI * 106 ≈ 666.02)
      const CIRCUMFERENCE = 2 * Math.PI * 106;
      const progressArc = document.getElementById('ring-progress-arc');
      const periodArc = document.getElementById('ring-period-arc');
      const fertileArc = document.getElementById('ring-fertile-arc');
      const activeLegendDot = document.getElementById('ring-legend-active-dot');

      progressArc.style.stroke = phaseInfo.ringColor;
      activeLegendDot.style.backgroundColor = phaseInfo.ringColor;

      const fertilityPill = document.getElementById('ring-fertility-pill');

      if (!analysis.hasData) {
        document.getElementById('ring-sub-top').textContent = 'Selamat Datang';
        document.getElementById('ring-main-day').textContent = 'Belum Ada Data';
        document.getElementById('ring-countdown').textContent = 'Klik Mulai Haid Hari Ini untuk memulai prediksi otomatis';
        fertilityPill.textContent = 'Peluang: --';
        progressArc.style.strokeDashoffset = CIRCUMFERENCE * 0.75;
        periodArc.style.strokeDashoffset = CIRCUMFERENCE;
        fertileArc.style.strokeDashoffset = CIRCUMFERENCE;

        document.getElementById('dash-next-period-range').textContent = 'Menunggu data siklus';
        document.getElementById('dash-next-period-badge').textContent = '--';
        document.getElementById('dash-fertile-range').textContent = 'Menunggu data siklus';
        document.getElementById('dash-fertility-chance').textContent = '--';
        document.getElementById('dash-ovulation-date').textContent = 'Menunggu data siklus';
        document.getElementById('dash-cycle-meta').textContent = `Default ${analysis.avgCycleLength} hr`;
      } else {
        const totalLen = Math.max(analysis.avgCycleLength, analysis.currentCycleDay);
        const clampedDay = Math.min(Math.max(1, analysis.currentCycleDay), totalLen);
        const progressFraction = clampedDay / totalLen;

        progressArc.style.strokeDasharray = CIRCUMFERENCE;
        progressArc.style.strokeDashoffset = CIRCUMFERENCE * (1 - progressFraction);

        // Busur latar hari haid
        const periodFraction = Math.min(0.4, analysis.avgPeriodLength / totalLen);
        periodArc.style.strokeDasharray = `${CIRCUMFERENCE * periodFraction} ${CIRCUMFERENCE}`;
        periodArc.style.strokeDashoffset = 0;

        // Busur latar masa subur
        if (appState.settings.showFertile) {
          const ovuDayIdx = Math.max(8, analysis.avgCycleLength - 14);
          const fertileStartFraction = Math.max(0, (ovuDayIdx - 6) / totalLen);
          const fertileSpanFraction = Math.min(0.32, 7 / totalLen);
          fertileArc.style.strokeDasharray = `${CIRCUMFERENCE * fertileSpanFraction} ${CIRCUMFERENCE}`;
          fertileArc.style.strokeDashoffset = -CIRCUMFERENCE * fertileStartFraction;
        } else {
          fertileArc.style.strokeDashoffset = CIRCUMFERENCE;
        }

        // Teks tengah ring
        document.getElementById('ring-sub-top').textContent = analysis.isCurrentlyOnPeriod
          ? 'Haid Sedang Berlangsung'
          : 'Siklus Berjalan';
        document.getElementById('ring-main-day').textContent = `Hari ke-${analysis.currentCycleDay}`;

        if (analysis.daysUntilNextPeriod > 0) {
          document.getElementById('ring-countdown').textContent = `Haid berikutnya dalam ${analysis.daysUntilNextPeriod} hari`;
        } else if (analysis.daysUntilNextPeriod === 0) {
          document.getElementById('ring-countdown').textContent = 'Haid berikutnya diprediksi hari ini';
        } else {
          document.getElementById('ring-countdown').textContent = `Terlambat ${Math.abs(analysis.daysUntilNextPeriod)} hari dari perkiraan`;
        }

        // Pill tingkat peluang kehamilan
        fertilityPill.textContent = `Peluang Kehamilan: ${analysis.pregnancyChance}`;
        if (analysis.pregnancyChance === 'Tinggi') {
          fertilityPill.className = 'mt-2.5 text-[11px] font-bold px-2.5 py-0.5 rounded-full bg-[#10B981] text-white';
        } else if (analysis.pregnancyChance === 'Sedang') {
          fertilityPill.className = 'mt-2.5 text-[11px] font-bold px-2.5 py-0.5 rounded-full bg-emerald-100 text-emerald-800 border border-emerald-200';
        } else {
          fertilityPill.className = 'mt-2.5 text-[11px] font-bold px-2.5 py-0.5 rounded-full bg-slate-100 text-slate-600';
        }

        // Kartu Ringkasan Prediksi Mendatang
        document.getElementById('dash-cycle-meta').textContent = `Rata-rata ${analysis.avgCycleLength} hr • Haid ${analysis.avgPeriodLength} hr`;
        document.getElementById('dash-next-period-range').textContent = `${formatShortDate(analysis.nextPeriodStart)} – ${formatShortDate(analysis.nextPeriodEnd)}`;
        document.getElementById('dash-next-period-badge').textContent = analysis.daysUntilNextPeriod >= 0
          ? `${analysis.daysUntilNextPeriod} hr lagi`
          : `Telat ${Math.abs(analysis.daysUntilNextPeriod)} hr`;

        if (appState.settings.showFertile) {
          document.getElementById('dash-fertile-range').textContent = `${formatShortDate(analysis.fertileStart)} – ${formatShortDate(analysis.fertileEnd)}`;
          document.getElementById('dash-ovulation-date').textContent = formatIndonesianDate(analysis.ovulationDate);
          const fBadge = document.getElementById('dash-fertility-chance');
          fBadge.textContent = analysis.pregnancyChance;
          if (analysis.pregnancyChance === 'Tinggi') {
            fBadge.className = 'text-[11px] font-bold px-2.5 py-1 rounded-full bg-[#10B981] text-white shrink-0';
          } else if (analysis.pregnancyChance === 'Sedang') {
            fBadge.className = 'text-[11px] font-bold px-2.5 py-1 rounded-full bg-emerald-100 text-emerald-800 shrink-0';
          } else {
            fBadge.className = 'text-[11px] font-bold px-2.5 py-1 rounded-full bg-white text-slate-600 border border-emerald-200 shrink-0';
          }
        } else {
          document.getElementById('dash-fertile-range').textContent = 'Disembunyikan';
          document.getElementById('dash-ovulation-date').textContent = 'Aktifkan di Pengaturan';
          document.getElementById('dash-fertility-chance').textContent = 'Nonaktif';
        }
      }

      // Tombol Kontekstual: Mulai Haid Hari Ini / Selesai Haid Hari Ini
      const quickPeriodBtn = document.getElementById('btn-quick-period');
      const quickPeriodIcon = document.getElementById('btn-quick-period-icon');
      const quickPeriodText = document.getElementById('btn-quick-period-text');

      if (analysis.isCurrentlyOnPeriod) {
        quickPeriodBtn.className = 'min-h-[48px] px-4 py-3 rounded-2xl bg-rose-50 hover:bg-rose-100 text-[#F43F5E] border border-rose-200 font-extrabold text-sm transition-all flex items-center justify-center gap-2';
        quickPeriodIcon.setAttribute('data-lucide', 'check-circle-2');
        quickPeriodText.textContent = 'Selesai Haid Hari Ini';
      } else {
        quickPeriodBtn.className = 'min-h-[48px] px-4 py-3 rounded-2xl bg-[#F43F5E] hover:bg-rose-600 active:scale-[0.99] text-white font-bold text-sm shadow-sm transition-all flex items-center justify-center gap-2';
        quickPeriodIcon.setAttribute('data-lucide', 'droplet');
        quickPeriodText.textContent = 'Mulai Haid Hari Ini';
      }

      renderDashboardTodaySummary();
      renderPhaseInsight(analysis.phaseKey);
    }

    function updateSmartStatusBanner(analysis, today) {
      const bannerText = document.getElementById('smart-banner-text');
      const bannerChance = document.getElementById('smart-banner-chance');
      const bannerIcon = document.getElementById('smart-banner-icon');
      const bannerBox = document.getElementById('smart-status-banner');

      if (!analysis.hasData) {
        bannerText.textContent = 'Selamat datang di HaidKu! Catat hari pertama haidmu untuk mengaktifkan prediksi otomatis.';
        bannerChance.textContent = 'Siap Memantau';
        bannerIcon.setAttribute('data-lucide', 'sparkles');
        return;
      }

      bannerChance.textContent = `Peluang Kehamilan: ${analysis.pregnancyChance}`;

      if (analysis.isCurrentlyOnPeriod) {
        bannerBox.className = 'rounded-3xl bg-gradient-to-r from-[#F43F5E] to-rose-600 text-white p-4 sm:p-5 shadow-soft flex flex-col sm:flex-row sm:items-center justify-between gap-3';
        bannerIcon.setAttribute('data-lucide', 'droplets');
        bannerText.textContent = `Hari ke-${analysis.currentCycleDay} siklus (Menstruasi aktif). Jaga hidrasi dan istirahat cukup hari ini.`;
      } else if (today === analysis.ovulationDate && appState.settings.showFertile) {
        bannerBox.className = 'rounded-3xl bg-gradient-to-r from-[#10B981] to-teal-600 text-white p-4 sm:p-5 shadow-soft flex flex-col sm:flex-row sm:items-center justify-between gap-3';
        bannerIcon.setAttribute('data-lucide', 'sparkles');
        bannerText.textContent = 'Anda sedang dalam Puncak Ovulasi & Masa Subur hari ini! Peluang kehamilan berada pada tingkat tertinggi.';
      } else if (today >= analysis.fertileStart && today <= analysis.fertileEnd && appState.settings.showFertile) {
        bannerBox.className = 'rounded-3xl bg-gradient-to-r from-[#10B981] via-emerald-500 to-[#8B5CF6] text-white p-4 sm:p-5 shadow-soft flex flex-col sm:flex-row sm:items-center justify-between gap-3';
        bannerIcon.setAttribute('data-lucide', 'sprout');
        bannerText.textContent = `Anda sedang dalam Masa Subur (${formatShortDate(analysis.fertileStart)} – ${formatShortDate(analysis.fertileEnd)}). Puncak ovulasi pada ${formatIndonesianDate(analysis.ovulationDate)}.`;
      } else if (analysis.daysUntilNextPeriod > 0) {
        bannerBox.className = 'rounded-3xl bg-gradient-to-r from-[#F43F5E] via-rose-500 to-[#8B5CF6] text-white p-4 sm:p-5 shadow-soft flex flex-col sm:flex-row sm:items-center justify-between gap-3';
        bannerIcon.setAttribute('data-lucide', 'calendar-clock');
        bannerText.textContent = `Haid berikutnya diprediksi dalam ${analysis.daysUntilNextPeriod} hari (${formatIndonesianDate(analysis.nextPeriodStart)}).`;
      } else if (analysis.daysUntilNextPeriod === 0) {
        bannerBox.className = 'rounded-3xl bg-gradient-to-r from-[#F43F5E] to-[#8B5CF6] text-white p-4 sm:p-5 shadow-soft flex flex-col sm:flex-row sm:items-center justify-between gap-3';
        bannerIcon.setAttribute('data-lucide', 'bell-ring');
        bannerText.textContent = 'Haid berikutnya diprediksi dimulai hari ini. Siapkan pembalut dan catat bila aliran sudah muncul.';
      } else {
        bannerBox.className = 'rounded-3xl bg-gradient-to-r from-[#8B5CF6] to-indigo-600 text-white p-4 sm:p-5 shadow-soft flex flex-col sm:flex-row sm:items-center justify-between gap-3';
        bannerIcon.setAttribute('data-lucide', 'clock-alert');
        bannerText.textContent = `Siklus melewati perkiraan ${Math.abs(analysis.daysUntilNextPeriod)} hari. Klik "Mulai Haid Hari Ini" jika menstruasi sudah dimulai.`;
      }
    }

    function renderDashboardTodaySummary() {
      const today = getTodayISO();
      const log = appState.dailyLogs[today] || createEmptyLog();
      const summaryEl = document.getElementById('dash-today-summary');

      // Update Pelacak Hidrasi Otomatis + Progress Bar
      const waterVal = log.water || 0;
      const targetWater = 8;
      const pct = Math.min(100, Math.round((waterVal / targetWater) * 100));
      document.getElementById('dash-water-count').textContent = waterVal;
      document.getElementById('dash-water-label').textContent = `${waterVal} / ${targetWater} gelas (${(waterVal * 0.25).toFixed(2)} L)`;
      document.getElementById('dash-water-bar').style.width = `${pct}%`;

      const flowObj = FLOW_LEVELS.find((f) => f.id === log.flow) || FLOW_LEVELS[0];
      const symptomLabels = (log.symptoms || [])
        .map((id) => PHYSICAL_SYMPTOMS.find((s) => s.id === id)?.label)
        .filter(Boolean);
      const moodLabels = (log.moods || [])
        .map((id) => {
          const m = MOOD_OPTIONS.find((item) => item.id === id);
          return m ? `${m.emoji} ${m.label}` : null;
        })
        .filter(Boolean);

      let html = `
        <div class="flex items-center justify-between">
          <span class="text-slate-500">Aliran Menstruasi:</span>
          <span class="font-bold ${log.flow !== 'none' ? 'text-[#F43F5E]' : 'text-[#1E293B]'}">${flowObj.label}</span>
        </div>
      `;

      if (symptomLabels.length > 0) {
        html += `
          <div class="flex flex-wrap gap-1 pt-0.5">
            ${symptomLabels.map((lbl) => `<span class="px-2 py-0.5 rounded-lg bg-rose-50 text-[#F43F5E] border border-rose-200/70 text-[11px] font-semibold">${lbl}</span>`).join('')}
          </div>
        `;
      } else {
        html += `<p class="text-[11px] text-slate-400">Belum ada gejala fisik tercatat hari ini.</p>`;
      }

      if (moodLabels.length > 0) {
        html += `
          <div class="flex flex-wrap gap-1 pt-0.5">
            ${moodLabels.map((lbl) => `<span class="px-2 py-0.5 rounded-lg bg-violet-50 text-[#8B5CF6] border border-violet-200/70 text-[11px] font-semibold">${lbl}</span>`).join('')}
          </div>
        `;
      }

      if (log.bbt || log.sleep) {
        html += `
          <div class="flex items-center gap-3 pt-0.5 text-[11px] text-slate-500">
            ${log.bbt ? `<span>🌡️ BBT: <strong class="text-[#1E293B]">${log.bbt}°C</strong></span>` : ''}
            ${log.sleep ? `<span>🌙 Tidur: <strong class="text-[#1E293B]">${log.sleep} jam</strong></span>` : ''}
          </div>
        `;
      }

      summaryEl.innerHTML = html;
    }

    function renderPhaseInsight(phaseKey) {
      const info = PHASE_INSIGHTS[phaseKey] || PHASE_INSIGHTS.follicular;
      const analysis = analyzeCycles();

      const badge = document.getElementById('insight-badge');
      badge.textContent = phaseKey === analysis.phaseKey ? `${info.name} (Saat Ini)` : info.name;
      badge.className = `px-3 py-1 rounded-full text-xs font-bold border ${info.badgeClass}`;

      document.getElementById('insight-title').textContent = info.title;
      document.getElementById('insight-hormone').textContent = info.hormone;
      document.getElementById('insight-nutrition').textContent = info.nutrition;
      document.getElementById('insight-exercise').textContent = info.exercise;
      document.getElementById('insight-selfcare').textContent = info.selfcare;

      document.querySelectorAll('.phase-tab-btn').forEach((btn) => {
        const isSelected = btn.getAttribute('data-phase-tab') === phaseKey;
        if (isSelected) {
          btn.className = 'phase-tab-btn px-3 py-1.5 rounded-xl text-xs font-bold transition bg-white text-[#1E293B] shadow-2xs border border-rose-100';
        } else {
          btn.className = 'phase-tab-btn px-3 py-1.5 rounded-xl text-xs font-semibold transition text-slate-500 hover:text-[#1E293B]';
        }
      });
    }

    /**
     * Aksi Satu Klik Otomatis:
     * - "Mulai Haid Hari Ini": mencatat siklus baru hari ini, aliran "Sedang", tutup siklus sebelumnya.
     * - "Selesai Haid Hari Ini": memperbarui tanggal selesai dan menghitung ulang rata-rata durasi.
     */
    function handleQuickPeriodAction() {
      const analysis = analyzeCycles();
      const today = getTodayISO();

      if (analysis.isCurrentlyOnPeriod) {
        const latest = analysis.latestCycle;
        if (latest) {
          latest.endDate = today;
          latest.endedManually = true;
          if (!appState.dailyLogs[today]) {
            appState.dailyLogs[today] = createEmptyLog();
          }
          // Jika aliran hari ini belum diisi, tandai ringan sebagai hari terakhir haid
          if (appState.dailyLogs[today].flow === 'none') {
            appState.dailyLogs[today].flow = 'light';
          }
          saveState(true);
          renderDashboard();
          lucide.createIcons();
          showToast(`Selesai haid dicatat (${formatIndonesianDate(today)}). Rata-rata durasi diperbarui!`, 'success');
        }
      } else {
        // Tutup siklus sebelumnya jika belum tertutup rapi
        if (analysis.latestCycle && !analysis.latestCycle.endDate) {
          analysis.latestCycle.endDate = addDaysISO(analysis.latestCycle.startDate, analysis.avgPeriodLength - 1);
          analysis.latestCycle.endedManually = true;
        }

        // Buat siklus baru mulai hari ini dengan aliran "Sedang" (medium)
        if (!appState.dailyLogs[today]) {
          appState.dailyLogs[today] = createEmptyLog();
        }
        appState.dailyLogs[today].flow = 'medium';

        appState.cycles.push({
          id: 'cyc_' + Date.now(),
          startDate: today,
          endDate: addDaysISO(today, (Number(appState.settings.defaultPeriodLength) || 5) - 1),
          endedManually: false,
        });

        saveState(true);
        renderDashboard();
        lucide.createIcons();
        showToast('Siklus baru dimulai hari ini dengan aliran Sedang!', 'success');
      }
    }

    function adjustTodayWater(delta) {
      const today = getTodayISO();
      if (!appState.dailyLogs[today]) {
        appState.dailyLogs[today] = createEmptyLog();
      }
      const current = appState.dailyLogs[today].water || 0;
      appState.dailyLogs[today].water = Math.max(0, Math.min(30, current + delta));
      saveState(true);
      renderDashboardTodaySummary();
    }

    /* =========================================================================
       7. RENDER TAB 2: KALENDER SIKLUS INTERAKTIF
       ========================================================================= */
    function changeCalendarMonth(offset) {
      calendarViewMonth += offset;
      if (calendarViewMonth > 11) {
        calendarViewMonth = 0;
        calendarViewYear += 1;
      } else if (calendarViewMonth < 0) {
        calendarViewMonth = 11;
        calendarViewYear -= 1;
      }
      renderCalendar();
    }

    function jumpCalendarToday() {
      const now = new Date();
      calendarViewYear = now.getFullYear();
      calendarViewMonth = now.getMonth();
      renderCalendar();
    }

    function renderCalendar() {
      document.getElementById('calendar-month-title').textContent = `${MONTH_NAMES_ID[calendarViewMonth]} ${calendarViewYear}`;

      const gridEl = document.getElementById('calendar-grid');
      const analysis = analyzeCycles();
      const todayISO = getTodayISO();

      const firstDayOfMonth = new Date(calendarViewYear, calendarViewMonth, 1, 12, 0, 0);
      const startWeekday = (firstDayOfMonth.getDay() + 6) % 7;
      const daysInMonth = new Date(calendarViewYear, calendarViewMonth + 1, 0).getDate();

      let cellsHTML = '';

      for (let i = 0; i < startWeekday; i++) {
        cellsHTML += `<div class="h-14 sm:h-20 rounded-2xl bg-rose-50/30"></div>`;
      }

      for (let day = 1; day <= daysInMonth; day++) {
        const dateObj = new Date(calendarViewYear, calendarViewMonth, day, 12, 0, 0);
        const dateISO = toISODate(dateObj);
        const info = getDateClassification(dateISO, analysis);
        const isToday = dateISO === todayISO;

        let cellClasses = 'bg-[#FFF8F9] hover:bg-rose-50/70 border border-rose-100/80 text-[#1E293B]';
        let subBadgeHTML = '';

        if (info.isRecordedPeriod) {
          const flowObj = FLOW_LEVELS.find((f) => f.id === info.loggedFlow) || FLOW_LEVELS[3];
          const dropsCount = flowObj.drops || 2;
          cellClasses = 'bg-[#F43F5E] hover:bg-rose-600 border border-rose-600 text-white shadow-2xs';
          // 1-4 ikon tetes darah sesuai intensitas aliran
          const dropletSVG = `<svg class="w-2.5 h-2.5 inline-block" viewBox="0 0 24 24" fill="currentColor"><path d="M12 2.69l5.66 5.66a8 8 0 1 1-11.31 0z"/></svg>`;
          subBadgeHTML = `
            <div class="flex items-center justify-center gap-0.5 mt-0.5" title="Aliran: ${flowObj.label}">
              ${Array(dropsCount).fill(dropletSVG).join('')}
            </div>
          `;
        } else if (info.isOvulation) {
          cellClasses = 'bg-[#10B981] hover:bg-emerald-600 border border-emerald-600 text-white shadow-2xs';
          subBadgeHTML = `<span class="text-[11px] leading-none font-bold text-white mt-0.5" title="Puncak Ovulasi">✦</span>`;
        } else if (info.isFertile) {
          cellClasses = 'bg-emerald-50 hover:bg-emerald-100/80 border border-emerald-300 text-emerald-900';
          subBadgeHTML = `<span class="w-1.5 h-1.5 rounded-full bg-[#10B981] mt-1"></span>`;
        } else if (info.isPredictedPeriod) {
          cellClasses = 'bg-rose-50/90 hover:bg-rose-100/70 border-2 border-dashed border-[#F43F5E] text-rose-900';
          subBadgeHTML = `<span class="text-[9px] font-bold text-[#F43F5E] hidden sm:inline">Prediksi</span>`;
        }

        const todayRing = isToday
          ? (info.isRecordedPeriod || info.isOvulation ? 'ring-2 ring-offset-2 ring-[#1E293B]' : 'ring-2 ring-[#8B5CF6] font-extrabold')
          : '';

        const entryDot = info.hasDailyEntry
          ? `<span class="absolute top-1.5 right-1.5 w-2 h-2 rounded-full ${info.isRecordedPeriod || info.isOvulation ? 'bg-amber-200' : 'bg-[#8B5CF6]'}" title="Ada catatan harian"></span>`
          : '';

        const cycleDayMini = info.cycleDayNumber && info.cycleDayNumber > 0 && info.cycleDayNumber <= 60
          ? `<span class="hidden sm:block text-[9px] opacity-70 absolute top-1.5 left-2 font-semibold">H${info.cycleDayNumber}</span>`
          : '';

        cellsHTML += `
          <button
            type="button"
            onclick="openDateModal('${dateISO}')"
            class="relative h-14 sm:h-20 rounded-2xl p-1.5 flex flex-col items-center justify-center transition-all cursor-pointer select-none ${cellClasses} ${todayRing}"
          >
            ${cycleDayMini}
            ${entryDot}
            <span class="text-xs sm:text-sm font-extrabold leading-none">${day}</span>
            ${subBadgeHTML}
          </button>
        `;
      }

      gridEl.innerHTML = cellsHTML;
    }

    /* =========================================================================
       8. MODAL PENCATATAN CEPAT TANGGAL KALENDER
       ========================================================================= */
    function openDateModal(dateISO) {
      modalSelectedDate = dateISO;
      const existing = appState.dailyLogs[dateISO];
      modalDraft = existing
        ? JSON.parse(JSON.stringify(existing))
        : createEmptyLog();

      const analysis = analyzeCycles();
      const info = getDateClassification(dateISO, analysis);

      document.getElementById('modal-date-title').textContent = formatIndonesianDate(dateISO, true);
      const badgeEl = document.getElementById('modal-date-badge');

      if (info.isRecordedPeriod) {
        badgeEl.textContent = info.cycleDayNumber ? `Hari ke-${info.cycleDayNumber} • Haid Tercatat` : 'Haid Tercatat';
        badgeEl.className = 'text-[11px] font-bold uppercase tracking-wider px-2.5 py-0.5 rounded-full bg-rose-100 text-[#F43F5E]';
      } else if (info.isOvulation) {
        badgeEl.textContent = 'Puncak Ovulasi';
        badgeEl.className = 'text-[11px] font-bold uppercase tracking-wider px-2.5 py-0.5 rounded-full bg-emerald-100 text-[#10B981]';
      } else if (info.isFertile) {
        badgeEl.textContent = 'Masa Subur';
        badgeEl.className = 'text-[11px] font-bold uppercase tracking-wider px-2.5 py-0.5 rounded-full bg-emerald-50 text-emerald-700';
      } else if (info.isPredictedPeriod) {
        badgeEl.textContent = 'Prediksi Haid';
        badgeEl.className = 'text-[11px] font-bold uppercase tracking-wider px-2.5 py-0.5 rounded-full bg-rose-50 text-[#F43F5E]';
      } else {
        badgeEl.textContent = info.cycleDayNumber ? `Hari ke-${info.cycleDayNumber} Siklus` : 'Catatan Harian';
        badgeEl.className = 'text-[11px] font-bold uppercase tracking-wider px-2.5 py-0.5 rounded-full bg-violet-100 text-[#8B5CF6]';
      }

      renderModalControls();

      document.getElementById('modal-bbt').value = modalDraft.bbt || '';
      document.getElementById('modal-water').value = modalDraft.water || 0;
      document.getElementById('modal-notes').value = modalDraft.notes || '';

      const modal = document.getElementById('date-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
      lucide.createIcons();
    }

    function renderModalControls() {
      const flowContainer = document.getElementById('modal-flow-options');
      flowContainer.innerHTML = FLOW_LEVELS.map((f) => {
        const isSelected = modalDraft.flow === f.id;
        return `
          <button type="button" onclick="selectModalFlow('${f.id}')" class="px-2.5 py-2 rounded-xl border text-xs font-bold transition text-center ${isSelected ? f.activeClass : f.colorClass}">
            ${f.label}
          </button>
        `;
      }).join('');

      const symContainer = document.getElementById('modal-symptoms-grid');
      symContainer.innerHTML = PHYSICAL_SYMPTOMS.map((s) => {
        const active = (modalDraft.symptoms || []).includes(s.id);
        return `
          <button type="button" onclick="toggleModalSymptom('${s.id}')" class="px-2.5 py-1.5 rounded-xl border text-xs font-semibold transition ${active ? 'bg-rose-100 border-[#F43F5E] text-rose-950 font-bold' : 'bg-[#FFF8F9] border-rose-100 text-slate-600 hover:bg-rose-50'}">
            ${s.label}
          </button>
        `;
      }).join('');

      const moodContainer = document.getElementById('modal-moods-grid');
      moodContainer.innerHTML = MOOD_OPTIONS.map((m) => {
        const active = (modalDraft.moods || []).includes(m.id);
        return `
          <button type="button" onclick="toggleModalMood('${m.id}')" class="px-2.5 py-1.5 rounded-xl border text-xs font-semibold transition ${active ? 'bg-violet-100 border-[#8B5CF6] text-violet-950 font-bold' : 'bg-[#FFF8F9] border-rose-100 text-slate-600 hover:bg-violet-50'}">
            ${m.emoji} ${m.label}
          </button>
        `;
      }).join('');
    }

    function selectModalFlow(flowId) {
      modalDraft.flow = flowId;
      renderModalControls();
    }

    function toggleModalSymptom(id) {
      const idx = modalDraft.symptoms.indexOf(id);
      if (idx >= 0) modalDraft.symptoms.splice(idx, 1);
      else modalDraft.symptoms.push(id);
      renderModalControls();
    }

    function toggleModalMood(id) {
      const idx = modalDraft.moods.indexOf(id);
      if (idx >= 0) modalDraft.moods.splice(idx, 1);
      else modalDraft.moods.push(id);
      renderModalControls();
    }

    function saveDateModal() {
      if (!modalSelectedDate) return;
      const bbtVal = parseFloat(document.getElementById('modal-bbt').value);
      const waterVal = parseInt(document.getElementById('modal-water').value, 10);
      const notesVal = document.getElementById('modal-notes').value.trim();

      modalDraft.bbt = !isNaN(bbtVal) ? bbtVal : null;
      modalDraft.water = !isNaN(waterVal) ? Math.max(0, waterVal) : 0;
      modalDraft.notes = notesVal;

      appState.dailyLogs[modalSelectedDate] = modalDraft;
      syncCycleWithFlowLog(modalSelectedDate, modalDraft.flow);
      saveState(true);

      closeDateModal();
      renderCalendar();
      if (activeTab === 'dashboard') renderDashboard();
      lucide.createIcons();
    }

    function closeDateModal() {
      const modal = document.getElementById('date-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
      modalSelectedDate = null;
    }

    function jumpFromModalToFullLogger() {
      const targetDate = modalSelectedDate || getTodayISO();
      closeDateModal();
      openLoggerForDate(targetDate);
    }

    /* =========================================================================
       9. RENDER TAB 3: CATAT HARIAN (AUTO-SAVE REAL-TIME)
       ========================================================================= */
    function openLoggerForDate(dateISO) {
      loggerSelectedDate = dateISO;
      switchTab('logger');
    }

    function shiftLoggerDate(deltaDays) {
      loggerSelectedDate = addDaysISO(loggerSelectedDate, deltaDays);
      loadLoggerDate(loggerSelectedDate);
    }

    function loadLoggerDate(dateISO) {
      if (!dateISO) return;
      loggerSelectedDate = dateISO;
      document.getElementById('logger-date-input').value = dateISO;

      const existing = appState.dailyLogs[dateISO];
      loggerDraft = existing
        ? JSON.parse(JSON.stringify(existing))
        : createEmptyLog();

      const analysis = analyzeCycles();
      const info = getDateClassification(dateISO, analysis);
      let contextText = formatIndonesianDate(dateISO, true);
      if (info.cycleDayNumber && info.cycleDayNumber > 0) {
        contextText += ` • Hari ke-${info.cycleDayNumber} Siklus`;
      }
      if (info.isRecordedPeriod) contextText += ' • Menstruasi';
      else if (info.isOvulation) contextText += ' • Puncak Ovulasi';
      else if (info.isFertile) contextText += ' • Masa Subur';
      document.getElementById('logger-cycle-context').textContent = contextText;

      renderLoggerOptions();

      document.getElementById('logger-bbt').value = loggerDraft.bbt || '';
      document.getElementById('logger-weight').value = loggerDraft.weight || '';
      document.getElementById('logger-sleep').value = loggerDraft.sleep || '';
      document.getElementById('logger-notes').value = loggerDraft.notes || '';
      updateLoggerWaterUI();
      lucide.createIcons();
    }

    function renderLoggerOptions() {
      // 1. Intensitas Aliran
      const flowWrap = document.getElementById('logger-flow-options');
      flowWrap.innerHTML = FLOW_LEVELS.map((f) => {
        const selected = loggerDraft.flow === f.id;
        const droplets = f.drops === 0
          ? `<i data-lucide="ban" class="w-4 h-4 opacity-70"></i>`
          : `<div class="flex items-center gap-0.5">${Array(f.drops).fill('<i data-lucide="droplet" class="w-3.5 h-3.5 fill-current"></i>').join('')}</div>`;
        return `
          <button type="button" onclick="selectLoggerFlow('${f.id}')" class="p-3 rounded-2xl border transition flex flex-col items-center justify-center gap-1.5 min-h-[68px] ${selected ? f.activeClass + ' shadow-xs' : f.colorClass + ' hover:opacity-90'}">
            ${droplets}
            <span class="text-xs font-bold">${f.label}</span>
          </button>
        `;
      }).join('');

      // 2. Gejala Fisik
      const symWrap = document.getElementById('logger-symptoms-grid');
      symWrap.innerHTML = PHYSICAL_SYMPTOMS.map((s) => {
        const selected = (loggerDraft.symptoms || []).includes(s.id);
        return `
          <button type="button" onclick="toggleLoggerSymptom('${s.id}')" class="p-3 rounded-2xl border text-left transition flex items-center gap-2.5 min-h-[48px] ${selected ? 'bg-rose-50 border-[#F43F5E] text-rose-950 font-bold shadow-2xs' : 'bg-[#FFF8F9] border-rose-100 text-slate-600 hover:bg-rose-50/50 font-medium'}">
            <span class="w-7 h-7 rounded-xl flex items-center justify-center shrink-0 ${selected ? 'bg-[#F43F5E] text-white' : 'bg-white text-slate-500 border border-rose-100'}">
              <i data-lucide="${s.icon}" class="w-3.5 h-3.5"></i>
            </span>
            <span class="text-xs leading-tight">${s.label}</span>
          </button>
        `;
      }).join('');
      document.getElementById('logger-symptom-count').textContent = `${loggerDraft.symptoms.length} dipilih`;

      // 3. Suasana Hati / Mood
      const moodWrap = document.getElementById('logger-moods-grid');
      moodWrap.innerHTML = MOOD_OPTIONS.map((m) => {
        const selected = (loggerDraft.moods || []).includes(m.id);
        return `
          <button type="button" onclick="toggleLoggerMood('${m.id}')" class="p-3 rounded-2xl border transition flex items-center gap-2.5 min-h-[48px] ${selected ? 'bg-violet-50 border-[#8B5CF6] text-violet-950 font-bold shadow-2xs' : 'bg-[#FFF8F9] border-rose-100 text-slate-600 hover:bg-violet-50/50 font-medium'}">
            <span class="text-lg leading-none">${m.emoji}</span>
            <span class="text-xs">${m.label}</span>
          </button>
        `;
      }).join('');
      document.getElementById('logger-mood-count').textContent = `${loggerDraft.moods.length} dipilih`;
    }

    function commitLoggerDraftToStorage() {
      appState.dailyLogs[loggerSelectedDate] = JSON.parse(JSON.stringify(loggerDraft));
      syncCycleWithFlowLog(loggerSelectedDate, loggerDraft.flow);
      saveState(true);
    }

    function selectLoggerFlow(id) {
      loggerDraft.flow = id;
      renderLoggerOptions();
      lucide.createIcons();
      commitLoggerDraftToStorage();
    }

    function toggleLoggerSymptom(id) {
      const idx = loggerDraft.symptoms.indexOf(id);
      if (idx >= 0) loggerDraft.symptoms.splice(idx, 1);
      else loggerDraft.symptoms.push(id);
      renderLoggerOptions();
      lucide.createIcons();
      commitLoggerDraftToStorage();
    }

    function toggleLoggerMood(id) {
      const idx = loggerDraft.moods.indexOf(id);
      if (idx >= 0) loggerDraft.moods.splice(idx, 1);
      else loggerDraft.moods.push(id);
      renderLoggerOptions();
      lucide.createIcons();
      commitLoggerDraftToStorage();
    }

    function adjustLoggerWater(delta) {
      loggerDraft.water = Math.max(0, Math.min(30, (loggerDraft.water || 0) + delta));
      updateLoggerWaterUI();
      commitLoggerDraftToStorage();
    }

    function updateLoggerWaterUI() {
      const w = loggerDraft.water || 0;
      document.getElementById('logger-water-val').textContent = w;
      document.getElementById('logger-water-liter').textContent = `Setara ± ${(w * 0.25).toFixed(2)} Liter`;
    }

    function autoSaveLoggerInputs() {
      const bbt = parseFloat(document.getElementById('logger-bbt').value);
      const weight = parseFloat(document.getElementById('logger-weight').value);
      const sleep = parseFloat(document.getElementById('logger-sleep').value);
      const notes = document.getElementById('logger-notes').value.trim();

      loggerDraft.bbt = !isNaN(bbt) ? bbt : null;
      loggerDraft.weight = !isNaN(weight) ? weight : null;
      loggerDraft.sleep = !isNaN(sleep) ? sleep : null;
      loggerDraft.notes = notes;

      commitLoggerDraftToStorage();
    }

    function clearCurrentLoggerForm() {
      loggerDraft = createEmptyLog();
      renderLoggerOptions();
      document.getElementById('logger-bbt').value = '';
      document.getElementById('logger-weight').value = '';
      document.getElementById('logger-sleep').value = '';
      document.getElementById('logger-notes').value = '';
      updateLoggerWaterUI();
      lucide.createIcons();
      commitLoggerDraftToStorage();
    }

    /* =========================================================================
       10. RENDER TAB 4: ANALISIS & RIWAYAT SIKLUS (CHART.JS)
       ========================================================================= */
    function renderAnalytics() {
      const analysis = analyzeCycles();

      document.getElementById('stat-avg-cycle').textContent = `${analysis.avgCycleLength} Hari`;
      document.getElementById('stat-avg-period').textContent = `${analysis.avgPeriodLength} Hari`;

      const regEl = document.getElementById('stat-regularity');
      const regDescEl = document.getElementById('stat-regularity-desc');

      regEl.textContent = analysis.regularityStatus;
      if (analysis.cycleLengths.length < 2) {
        regEl.className = 'text-2xl sm:text-3xl font-extrabold text-[#10B981]';
        regDescEl.textContent = 'Catat minimal 2 siklus untuk analisis variasi';
      } else if (analysis.regularityTone === 'emerald') {
        regEl.className = 'text-2xl sm:text-3xl font-extrabold text-[#10B981]';
        regDescEl.textContent = `Variasi antar siklus stabil (${analysis.regularityDiff} hari)`;
      } else if (analysis.regularityTone === 'amber') {
        regEl.className = 'text-2xl sm:text-3xl font-extrabold text-amber-500';
        regDescEl.textContent = `Selisih siklus terpendek & terpanjang ${analysis.regularityDiff} hari`;
      } else {
        regEl.className = 'text-2xl sm:text-3xl font-extrabold text-[#F43F5E]';
        regDescEl.textContent = `Variasi siklus cukup lebar (${analysis.regularityDiff} hari)`;
      }

      renderCycleTrendChart(analysis);
      renderSymptomFreqChart();
      renderCycleHistoryList(analysis);
    }

    function renderCycleTrendChart(analysis) {
      const ctx = document.getElementById('cycleTrendChart').getContext('2d');
      if (cycleTrendChartInstance) {
        cycleTrendChartInstance.destroy();
      }

      sortCyclesAscending();
      const cycles = appState.cycles;
      const labels = [];
      const dataLengths = [];

      for (let i = 1; i < cycles.length; i++) {
        const len = diffDaysISO(cycles[i - 1].startDate, cycles[i].startDate);
        if (len >= 15 && len <= 65) {
          const dt = parseISODate(cycles[i - 1].startDate);
          labels.push(`${MONTH_NAMES_ID[dt.getMonth()].slice(0, 3)} ${dt.getFullYear()}`);
          dataLengths.push(len);
        }
      }

      if (dataLengths.length === 0) {
        labels.push('Default');
        dataLengths.push(analysis.avgCycleLength);
      }

      const avgLineData = dataLengths.map(() => analysis.avgCycleLength);

      cycleTrendChartInstance = new Chart(ctx, {
        type: 'bar',
        data: {
          labels,
          datasets: [
            {
              type: 'line',
              label: `Rata-rata (${analysis.avgCycleLength} hari)`,
              data: avgLineData,
              borderColor: '#10B981',
              borderWidth: 2.5,
              borderDash: [6, 6],
              pointRadius: 0,
              fill: false,
              tension: 0,
            },
            {
              type: 'bar',
              label: 'Panjang Siklus (Hari)',
              data: dataLengths,
              backgroundColor: 'rgba(244, 63, 94, 0.82)',
              hoverBackgroundColor: '#F43F5E',
              borderRadius: 10,
              maxBarThickness: 42,
            },
          ],
        },
        options: {
          responsive: true,
          maintainAspectRatio: false,
          plugins: {
            legend: {
              position: 'bottom',
              labels: { boxWidth: 12, font: { family: 'Plus Jakarta Sans', size: 11 } },
            },
            tooltip: {
              backgroundColor: '#1E293B',
              padding: 10,
              cornerRadius: 10,
            },
          },
          scales: {
            y: {
              min: 15,
              suggestedMax: 38,
              grid: { color: '#FFF1F3' },
              ticks: { font: { size: 11 }, color: '#64748B' },
            },
            x: {
              grid: { display: false },
              ticks: { font: { size: 11, weight: '600' }, color: '#1E293B' },
            },
          },
        },
      });
    }

    function renderSymptomFreqChart() {
      const ctx = document.getElementById('symptomFreqChart').getContext('2d');
      if (symptomFreqChartInstance) {
        symptomFreqChartInstance.destroy();
      }

      const counts = {};
      Object.values(appState.dailyLogs).forEach((log) => {
        (log.symptoms || []).forEach((sId) => {
          const item = PHYSICAL_SYMPTOMS.find((s) => s.id === sId);
          if (item) {
            const key = item.label;
            counts[key] = (counts[key] || 0) + 1;
          }
        });
        (log.moods || []).forEach((mId) => {
          const item = MOOD_OPTIONS.find((m) => m.id === mId);
          if (item) {
            const key = `${item.emoji} ${item.label}`;
            counts[key] = (counts[key] || 0) + 1;
          }
        });
      });

      const sortedEntries = Object.entries(counts)
        .sort((a, b) => b[1] - a[1])
        .slice(0, 8);

      const labels = sortedEntries.length > 0 ? sortedEntries.map((e) => e[0]) : ['Belum ada gejala/mood'];
      const values = sortedEntries.length > 0 ? sortedEntries.map((e) => e[1]) : [0];
      const bgColors = sortedEntries.map(([lbl]) =>
        /[\u{1F300}-\u{1F9FF}]/u.test(lbl) ? 'rgba(139, 92, 246, 0.82)' : 'rgba(244, 63, 94, 0.78)'
      );

      symptomFreqChartInstance = new Chart(ctx, {
        type: 'bar',
        data: {
          labels,
          datasets: [
            {
              label: 'Jumlah Hari Tercatat',
              data: values,
              backgroundColor: bgColors.length > 0 ? bgColors : ['#E2E8F0'],
              borderRadius: 8,
              maxBarThickness: 22,
            },
          ],
        },
        options: {
          indexAxis: 'y',
          responsive: true,
          maintainAspectRatio: false,
          plugins: {
            legend: { display: false },
            tooltip: {
              backgroundColor: '#1E293B',
              padding: 10,
              cornerRadius: 10,
            },
          },
          scales: {
            x: {
              beginAtZero: true,
              ticks: { stepSize: 1, font: { size: 11 }, color: '#64748B' },
              grid: { color: '#FFF1F3' },
            },
            y: {
              grid: { display: false },
              ticks: { font: { size: 11, weight: '600' }, color: '#1E293B' },
            },
          },
        },
      });
    }

    function renderCycleHistoryList(analysis) {
      const container = document.getElementById('cycle-history-list');
      sortCyclesAscending();
      const cycles = appState.cycles;

      if (cycles.length === 0) {
        container.innerHTML = `
          <div class="text-center py-10 px-4 rounded-2xl bg-[#FFF8F9] border border-dashed border-rose-200">
            <p class="text-sm font-bold text-[#1E293B]">Belum ada riwayat siklus tercatat</p>
            <p class="text-xs text-slate-500 mt-1">Klik "Tambah Riwayat Haid Manual" di atas atau gunakan tombol Mulai Haid di Beranda.</p>
          </div>
        `;
        return;
      }

      const itemsHTML = [];
      for (let i = cycles.length - 1; i >= 0; i--) {
        const cyc = cycles[i];
        const isLatest = i === cycles.length - 1;
        const startDt = parseISODate(cyc.startDate);
        const titleMonth = `${MONTH_NAMES_ID[startDt.getMonth()]} ${startDt.getFullYear()}`;
        const endDateStr = cyc.endDate || addDaysISO(cyc.startDate, analysis.avgPeriodLength - 1);
        const periodDuration = diffDaysISO(cyc.startDate, endDateStr) + 1;

        let cycleLenBadge = '';
        if (i < cycles.length - 1) {
          const nextStart = cycles[i + 1].startDate;
          const len = diffDaysISO(cyc.startDate, nextStart);
          cycleLenBadge = `<span class="px-2.5 py-1 rounded-full bg-violet-50 text-[#8B5CF6] text-xs font-bold">Panjang Siklus ${len} hari</span>`;
        } else {
          cycleLenBadge = `<span class="px-2.5 py-1 rounded-full bg-rose-100 text-[#F43F5E] text-xs font-bold">Siklus Aktif (Hari ke-${analysis.currentCycleDay})</span>`;
        }

        itemsHTML.push(`
          <div class="p-4 rounded-2xl border ${isLatest ? 'border-rose-200 bg-rose-50/40' : 'border-rose-100 bg-[#FFF8F9]'} flex flex-col sm:flex-row sm:items-center justify-between gap-3">
            <div class="space-y-1">
              <div class="flex flex-wrap items-center gap-2">
                <span class="font-extrabold text-sm text-[#1E293B]">Periode ${titleMonth}</span>
                ${cycleLenBadge}
              </div>
              <p class="text-xs text-slate-600">
                <span>Mulai: <strong class="text-[#F43F5E]">${formatIndonesianDate(cyc.startDate)}</strong></span>
                <span class="mx-1.5 text-slate-300">•</span>
                <span>Selesai: <strong class="text-[#1E293B]">${formatIndonesianDate(endDateStr)}</strong></span>
                <span class="mx-1.5 text-slate-300">•</span>
                <span>Durasi Haid: <strong class="text-[#8B5CF6]">${periodDuration} hari</strong></span>
              </p>
            </div>

            <div class="flex items-center gap-2 self-end sm:self-center">
              <button onclick="openLoggerForDate('${cyc.startDate}')" class="px-3 py-1.5 rounded-xl bg-white border border-rose-200 hover:bg-rose-50 text-xs font-bold text-[#1E293B] transition">
                Lihat Catatan
              </button>
              <button onclick="confirmDeleteCycle('${cyc.id}')" aria-label="Hapus riwayat siklus" class="p-2 rounded-xl text-slate-400 hover:text-[#F43F5E] hover:bg-rose-100/70 transition">
                <i data-lucide="trash-2" class="w-4 h-4"></i>
              </button>
            </div>
          </div>
        `);
      }

      container.innerHTML = itemsHTML.join('');
      lucide.createIcons();
    }

    function toggleManualCycleForm() {
      const form = document.getElementById('manual-cycle-form');
      form.classList.toggle('hidden');
      if (!form.classList.contains('hidden')) {
        const today = getTodayISO();
        document.getElementById('manual-start-date').value = addDaysISO(today, -4);
        document.getElementById('manual-end-date').value = today;
      }
    }

    function submitManualCycle() {
      const startISO = document.getElementById('manual-start-date').value;
      const endISO = document.getElementById('manual-end-date').value;

      if (!startISO || !endISO) {
        showToast('Harap isi tanggal mulai dan tanggal selesai haid.', 'error');
        return;
      }
      if (endISO < startISO) {
        showToast('Tanggal selesai tidak boleh lebih awal dari tanggal mulai.', 'error');
        return;
      }
      const duration = diffDaysISO(startISO, endISO) + 1;
      if (duration > 15) {
        showToast('Durasi satu periode haid maksimal 15 hari.', 'error');
        return;
      }

      appState.cycles.push({
        id: 'cyc_' + Date.now(),
        startDate: startISO,
        endDate: endISO,
        endedManually: true,
      });

      let cursor = startISO;
      let idx = 0;
      while (cursor <= endISO) {
        if (!appState.dailyLogs[cursor]) {
          appState.dailyLogs[cursor] = createEmptyLog();
        }
        if (appState.dailyLogs[cursor].flow === 'none') {
          appState.dailyLogs[cursor].flow = idx === 1 ? 'heavy' : idx === duration - 1 ? 'light' : 'medium';
        }
        cursor = addDaysISO(cursor, 1);
        idx++;
      }

      saveState(true);
      toggleManualCycleForm();
      renderAnalytics();
    }

    function confirmDeleteCycle(cycleId) {
      openConfirmModal({
        title: 'Hapus Riwayat Siklus?',
        message: 'Periode haid ini akan dihapus dari daftar riwayat dan aliran haid pada tanggal tersebut akan dibersihkan.',
        confirmText: 'Hapus Riwayat',
        isDanger: true,
        onConfirm: () => {
          const target = appState.cycles.find((c) => c.id === cycleId);
          if (target) {
            const endRef = target.endDate || target.startDate;
            let cursor = target.startDate;
            while (cursor <= endRef) {
              if (appState.dailyLogs[cursor]) {
                appState.dailyLogs[cursor].flow = 'none';
              }
              cursor = addDaysISO(cursor, 1);
            }
          }
          appState.cycles = appState.cycles.filter((c) => c.id !== cycleId);
          saveState(true);
          renderAnalytics();
        },
      });
    }

    /* =========================================================================
       11. RENDER TAB 5: PENGATURAN & CADANGAN DATA
       ========================================================================= */
    function renderSettings() {
      document.getElementById('setting-username').value = appState.settings.userName || '';
      document.getElementById('setting-cycle-length').value = appState.settings.defaultCycleLength || 28;
      document.getElementById('setting-cycle-length-val').textContent = `${appState.settings.defaultCycleLength || 28} Hari`;

      document.getElementById('setting-period-length').value = appState.settings.defaultPeriodLength || 5;
      document.getElementById('setting-period-length-val').textContent = `${appState.settings.defaultPeriodLength || 5} Hari`;

      document.getElementById('setting-show-fertile').checked = Boolean(appState.settings.showFertile);
      document.getElementById('setting-show-banner').checked = appState.settings.showSmartBanner !== false;
    }

    function handleRealtimeSliderChange() {
      const cycleLen = parseInt(document.getElementById('setting-cycle-length').value, 10);
      const periodLen = parseInt(document.getElementById('setting-period-length').value, 10);
      document.getElementById('setting-cycle-length-val').textContent = `${cycleLen} Hari`;
      document.getElementById('setting-period-length-val').textContent = `${periodLen} Hari`;
      updateSettingsFromUI();
    }

    function updateSettingsFromUI() {
      const nameVal = document.getElementById('setting-username').value.trim();
      const cycleLen = parseInt(document.getElementById('setting-cycle-length').value, 10);
      const periodLen = parseInt(document.getElementById('setting-period-length').value, 10);
      const showFertile = document.getElementById('setting-show-fertile').checked;
      const showSmartBanner = document.getElementById('setting-show-banner').checked;

      appState.settings.userName = nameVal || 'Sahabat HaidKu';
      appState.settings.defaultCycleLength = Math.min(45, Math.max(21, cycleLen || 28));
      appState.settings.defaultPeriodLength = Math.min(10, Math.max(2, periodLen || 5));
      appState.settings.showFertile = showFertile;
      appState.settings.showSmartBanner = showSmartBanner;

      saveState(true);
    }

    function exportDataJSON() {
      try {
        const exportPayload = {
          appName: 'HaidKu',
          exportedAt: new Date().toISOString(),
          data: appState,
        };
        const blob = new Blob([JSON.stringify(exportPayload, null, 2)], { type: 'application/json' });
        const url = URL.createObjectURL(blob);
        const a = document.createElement('a');
        a.href = url;
        a.download = `haidku-backup-${getTodayISO()}.json`;
        document.body.appendChild(a);
        a.click();
        a.remove();
        URL.revokeObjectURL(url);
        showToast(`Backup haidku-backup-${getTodayISO()}.json diunduh!`, 'success');
      } catch (err) {
        console.error(err);
        showToast('Terjadi kesalahan saat mengekspor data.', 'error');
      }
    }

    function importDataJSON(event) {
      const file = event.target.files && event.target.files[0];
      if (!file) return;

      const reader = new FileReader();
      reader.onload = (e) => {
        try {
          const parsed = JSON.parse(e.target.result);
          const candidate = parsed.data ? parsed.data : parsed;

          if (!candidate || !Array.isArray(candidate.cycles) || typeof candidate.dailyLogs !== 'object') {
            throw new Error('Format file JSON tidak valid');
          }

          appState = {
            settings: { ...appState.settings, ...(candidate.settings || {}) },
            cycles: candidate.cycles,
            dailyLogs: candidate.dailyLogs,
          };
          saveState(false);
          renderSettings();
          showToast('Data berhasil dipulihkan dari file JSON!', 'success');
        } catch (err) {
          console.error(err);
          showToast('File JSON tidak valid atau rusak.', 'error');
        } finally {
          event.target.value = '';
        }
      };
      reader.readAsText(file);
    }

    function confirmLoadSimulationData() {
      openConfirmModal({
        title: 'Isi Data Simulasi HaidKu?',
        message: 'Data saat ini akan digantikan dengan contoh 3 siklus menstruasi realistis lengkap dengan gejala, mood, dan suhu basal tubuh (BBT).',
        confirmText: 'Muat Data Simulasi',
        isDanger: false,
        onConfirm: () => {
          appState = buildRealisticSeedData();
          saveState(false);
          renderSettings();
          showToast('Data simulasi 3 siklus berhasil dimuat!', 'success');
        },
      });
    }

    function confirmResetAllData() {
      openConfirmModal({
        title: 'Reset Semua Data HaidKu?',
        message: 'Seluruh riwayat siklus, catatan gejala harian, mood, dan metrik kesehatan akan dihapus permanen dari penyimpanan lokal.',
        confirmText: 'Reset Semua',
        isDanger: true,
        onConfirm: () => {
          appState = {
            settings: { ...appState.settings },
            cycles: [],
            dailyLogs: {},
          };
          saveState(false);
          renderSettings();
          showToast('Semua data telah direset bersih.', 'info');
        },
      });
    }

    /* =========================================================================
       12. INISIALISASI APLIKASI HAIDKU
       ========================================================================= */
    function initApp() {
      loadState();

      const todayISO = getTodayISO();
      document.getElementById('header-today-text').textContent = formatIndonesianDate(todayISO, false);

      document.getElementById('date-modal').addEventListener('click', (e) => {
        if (e.target.id === 'date-modal') closeDateModal();
      });
      document.getElementById('confirm-modal').addEventListener('click', (e) => {
        if (e.target.id === 'confirm-modal') closeConfirmModal();
      });

      switchTab('dashboard');
    }

    window.addEventListener('DOMContentLoaded', initApp);
  </script>
</body>
</html>
