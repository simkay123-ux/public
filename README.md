<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="google-site-verification" content="M3UxEOF7bQ_sEsWQA9RLJ360cxRNuLp--1uURj54I_Q" />
  <title>Simon Momoh — Creative Graphic Designer &amp; Visual Storyteller</title>
  <!-- Favicon -->
  <link rel="icon" type="image/jpeg" href="headshot.jpg" />
  <link rel="apple-touch-icon" href="headshot.jpg" />
  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Syne (Display) & Inter (Body) -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&family=Syne:wght@500;600;700;800&display=swap" rel="stylesheet" />

  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            display: ['Syne', 'sans-serif'],
            sans: ['Inter', 'sans-serif'],
          },
          colors: {
            studio: '#0A0A0C',
            surface: '#121216',
            card: '#16161B',
            offwhite: '#F4F3EF',
            coral: '#FF5A36',
            lime: '#E8FF47',
          }
        }
      }
    }
  </script>

  <style>
    body {
      background-color: #0A0A0C;
      color: #F4F3EF;
      font-family: 'Inter', sans-serif;
      overflow-x: hidden;
    }

    /* Subtle architectural dot/grid background */
    .bg-grid {
      background-image:
        linear-gradient(to right, rgba(244, 243, 239, 0.035) 1px, transparent 1px),
        linear-gradient(to bottom, rgba(244, 243, 239, 0.035) 1px, transparent 1px);
      background-size: 64px 64px;
    }

    /* Subtle film grain overlay */
    .noise-overlay {
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 40;
      opacity: 0.03;
      background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noiseFilter'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.85' numOctaves='3' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noiseFilter)'/%3E%3C/svg%3E");
    }

    /* Card hover zoom & subtle lift */
    .work-card {
      transition: transform 0.38s cubic-bezier(0.22, 1, 0.36, 1), border-color 0.3s ease, box-shadow 0.35s ease;
    }
    .work-card:hover {
      transform: translateY(-6px);
      border-color: rgba(232, 255, 71, 0.35);
      box-shadow: 0 20px 50px -20px rgba(0, 0, 0, 0.8), 0 0 30px -15px rgba(255, 90, 54, 0.25);
    }
    .work-card img,
    .work-card video {
      transition: transform 0.55s cubic-bezier(0.22, 1, 0.36, 1);
    }
    .work-card:hover img,
    .work-card:hover video {
      transform: scale(1.05);
    }

    /* Custom scrollbar */
    ::-webkit-scrollbar { width: 8px; }
    ::-webkit-scrollbar-track { background: #0A0A0C; }
    ::-webkit-scrollbar-thumb { background: #26262E; border-radius: 999px; }
    ::-webkit-scrollbar-thumb:hover { background: #FF5A36; }

    /* Modal animation */
    @keyframes modalFadeIn {
      from { opacity: 0; transform: scale(0.96); }
      to { opacity: 1; transform: scale(1); }
    }
    .modal-animate {
      animation: modalFadeIn 0.28s cubic-bezier(0.22, 1, 0.36, 1) forwards;
    }

    /* Filter pill transitions */
    .filter-btn {
      transition: all 0.25s ease;
    }
    .filter-btn.active {
      background-color: #E8FF47;
      color: #0A0A0C;
      border-color: #E8FF47;
      font-weight: 600;
    }
  </style>
</head>
<body class="bg-studio bg-grid text-offwhite antialiased selection:bg-lime selection:text-studio">
  <!-- Subtle noise texture -->
  <div class="noise-overlay"></div>

  <!-- Sticky Glassmorphic Navbar -->
  <header class="sticky top-0 z-30 w-full backdrop-blur-xl bg-studio/75 border-b border-white/10">
    <div class="max-w-7xl mx-auto px-5 sm:px-8 h-16 sm:h-20 flex items-center justify-between">
      <a href="#" class="flex items-center gap-2.5 group">
        <img
          src="headshot.jpg"
          alt="Simon Momoh"
          class="w-8 h-8 rounded-lg object-cover object-top border border-white/15"
        />
        <span class="font-display font-bold text-base sm:text-lg tracking-tight text-offwhite group-hover:text-lime transition-colors">
          Simon Momoh
        </span>
      </a>

      <nav class="hidden md:flex items-center gap-8 text-sm text-offwhite/70">
        <a href="#work" class="hover:text-offwhite transition-colors">Selected Work</a>
        <a href="#capabilities" class="hover:text-offwhite transition-colors">Experience</a>
        <a href="#contact" class="hover:text-offwhite transition-colors">Contact</a>
      </nav>

      <div class="flex items-center gap-3">
        <a href="https://drive.google.com/drive/folders/1Kf9aUU1ChauuQEdjwEbOe-9KpFaPqpvA?usp=drive_link" target="_blank" rel="noopener noreferrer"
           class="px-4 py-2 rounded-full text-xs sm:text-sm font-medium border border-white/15 bg-white/5 hover:bg-white/10 hover:border-lime/50 transition-all flex items-center gap-2">
          <span>Drive Folder</span>
          <svg class="w-3.5 h-3.5 text-lime" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M7 17L17 7M7 7h10v10"/>
          </svg>
        </a>
      </div>
    </div>
  </header>

  <main>
    <!-- HERO SECTION -->
    <section class="relative max-w-7xl mx-auto px-5 sm:px-8 pt-16 sm:pt-24 pb-16 sm:pb-24">
      <!-- Decorative ambient glow -->
      <div class="absolute -top-10 left-1/4 w-72 h-72 sm:w-96 sm:h-96 bg-coral/15 rounded-full blur-[120px] pointer-events-none"></div>
      <div class="absolute top-20 right-10 w-64 h-64 sm:w-80 sm:h-80 bg-lime/10 rounded-full blur-[120px] pointer-events-none"></div>

      <div class="relative z-10 max-w-4xl">
        <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full border border-white/10 bg-white/5 text-xs font-medium text-offwhite/80 mb-6 sm:mb-8">
          <span class="w-2 h-2 rounded-full bg-lime animate-pulse"></span>
          <span>Available for Creative Design &amp; Remote Roles • Ile-Ife, Nigeria</span>
        </div>

        <h1 class="font-display font-extrabold text-4xl sm:text-6xl lg:text-7xl tracking-tight leading-[1.03] text-offwhite">
          Visual Stories Built With <span class="text-transparent bg-clip-text bg-gradient-to-r from-coral via-amber-300 to-lime">Engineering Precision.</span>
        </h1>

        <p class="mt-6 text-base sm:text-lg lg:text-xl text-offwhite/70 max-w-2xl leading-relaxed font-normal">
          I’m <strong class="text-offwhite font-semibold">Simon Momoh</strong> — a Creative Designer &amp; Civil Engineering student at OAU. I bridge analytical structure with bold visual storytelling across commercial clients like <span class="text-offwhite">Leica</span>, live Shopify e-commerce brands, editorial layouts, and vibrant campus community campaigns (<span class="text-offwhite">CWCR OAU</span>).
        </p>

        <div class="mt-8 sm:mt-10 flex flex-wrap items-center gap-4">
          <a href="#work"
             class="px-7 py-3.5 rounded-full bg-offwhite text-studio font-semibold text-sm sm:text-base hover:bg-lime transition-all shadow-lg shadow-white/5 flex items-center gap-2">
            <span>Explore Work</span>
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M19 14l-7 7m0 0l-7-7m7 7V3"/>
            </svg>
          </a>
          <a href="https://drive.google.com/drive/folders/1Kf9aUU1ChauuQEdjwEbOe-9KpFaPqpvA?usp=drive_link" target="_blank" rel="noopener noreferrer"
             class="px-7 py-3.5 rounded-full border border-white/20 bg-white/5 text-offwhite font-medium text-sm sm:text-base hover:border-coral hover:text-coral transition-all flex items-center gap-2">
            <span>Open Full Drive Folder</span>
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14"/>
            </svg>
          </a>
        </div>
      </div>

      <!-- Floating Stats Strip -->
      <div class="relative z-10 mt-14 sm:mt-20 grid grid-cols-1 sm:grid-cols-3 gap-4 max-w-4xl">
        <div class="rounded-2xl border border-white/10 bg-surface/80 backdrop-blur-md p-5 sm:p-6">
          <div class="font-display font-bold text-2xl sm:text-3xl text-lime">20+</div>
          <div class="mt-1 text-xs sm:text-sm text-offwhite/65">Featured Designs &amp; Campaigns</div>
        </div>
        <div class="rounded-2xl border border-white/10 bg-surface/80 backdrop-blur-md p-5 sm:p-6">
          <div class="font-display font-bold text-2xl sm:text-3xl text-coral">3+ Years</div>
          <div class="mt-1 text-xs sm:text-sm text-offwhite/65">Freelance &amp; Community Design</div>
        </div>
        <div class="rounded-2xl border border-white/10 bg-surface/80 backdrop-blur-md p-5 sm:p-6">
          <div class="font-display font-bold text-2xl sm:text-3xl text-offwhite">Adobe &amp; Canva</div>
          <div class="mt-1 text-xs sm:text-sm text-offwhite/65">Photoshop, InDesign, CapCut, Blender</div>
        </div>
      </div>
    </section>

    <!-- INTERACTIVE PORTFOLIO GALLERY -->
    <section id="work" class="max-w-7xl mx-auto px-5 sm:px-8 py-12 sm:py-20 border-t border-white/10">
      <div class="flex flex-col lg:flex-row lg:items-end justify-between gap-6 mb-10 sm:mb-12">
        <div>
          <p class="text-xs uppercase tracking-[0.2em] text-coral font-semibold mb-2">Portfolio Archive • 2026</p>
          <h2 class="font-display font-bold text-3xl sm:text-5xl tracking-tight text-offwhite">
            Selected Works
          </h2>
        </div>

        <!-- Category Filter Pills -->
        <div id="filterBar" class="flex flex-wrap gap-2">
          <button data-filter="All" class="filter-btn active px-4 py-2 rounded-full text-xs sm:text-sm border border-white/15 bg-white/5 text-offwhite/80 hover:border-white/40">
            All <span class="opacity-60 ml-1" id="count-All">(22)</span>
          </button>
          <button data-filter="Event Flyers" class="filter-btn px-4 py-2 rounded-full text-xs sm:text-sm border border-white/15 bg-white/5 text-offwhite/80 hover:border-white/40">
            Event Flyers
          </button>
          <button data-filter="Seasonal & Tribute" class="filter-btn px-4 py-2 rounded-full text-xs sm:text-sm border border-white/15 bg-white/5 text-offwhite/80 hover:border-white/40">
            Seasonal &amp; Tribute
          </button>
          <button data-filter="Branding & Merch" class="filter-btn px-4 py-2 rounded-full text-xs sm:text-sm border border-white/15 bg-white/5 text-offwhite/80 hover:border-white/40">
            Branding &amp; Merch
          </button>
          <button data-filter="Academic & Orientation" class="filter-btn px-4 py-2 rounded-full text-xs sm:text-sm border border-white/15 bg-white/5 text-offwhite/80 hover:border-white/40">
            Academic &amp; Orientation
          </button>
          <button data-filter="Motion & Reels" class="filter-btn px-4 py-2 rounded-full text-xs sm:text-sm border border-white/15 bg-white/5 text-offwhite/80 hover:border-white/40">
            Motion &amp; Reels
          </button>
        </div>
      </div>

      <!-- Gallery Grid -->
      <div id="galleryGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-5 sm:gap-6">
        <!-- Cards injected by JavaScript -->
      </div>
    </section>

    <!-- FEATURED EXPERIENCE & CAPABILITIES STRIP -->
    <section id="capabilities" class="max-w-7xl mx-auto px-5 sm:px-8 py-16 sm:py-24 border-t border-white/10">
      <div class="mb-10 sm:mb-12">
        <p class="text-xs uppercase tracking-[0.2em] text-lime font-semibold mb-2">Beyond the Grid</p>
        <h2 class="font-display font-bold text-3xl sm:text-4xl tracking-tight text-offwhite">
          Experience &amp; Capabilities
        </h2>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-5">
        <div class="rounded-2xl border border-white/10 bg-surface p-6 flex flex-col justify-between hover:border-coral/40 transition-colors">
          <div>
            <span class="inline-block px-2.5 py-1 rounded-md bg-coral/15 text-coral text-xs font-semibold mb-4">Commercial</span>
            <h3 class="font-display font-bold text-xl text-offwhite mb-2">Leica Presentation Design</h3>
            <p class="text-sm text-offwhite/65 leading-relaxed">
              Delivered polished corporate slide decks, visual identity assets, and clean branded layouts aligned with strict aesthetic guidelines.
            </p>
          </div>
        </div>

        <div class="rounded-2xl border border-white/10 bg-surface p-6 flex flex-col justify-between hover:border-lime/40 transition-colors">
          <div>
            <span class="inline-block px-2.5 py-1 rounded-md bg-lime/15 text-lime text-xs font-semibold mb-4">E-Commerce</span>
            <h3 class="font-display font-bold text-xl text-offwhite mb-2">Shopify &amp; Storefronts</h3>
            <p class="text-sm text-offwhite/65 leading-relaxed">
              Hands-on catalog presentation, product listing design, and storefront visuals for live brands including <strong class="text-offwhite">luvmypatio.com</strong> and <strong class="text-offwhite">Justrite Unique Link</strong>.
            </p>
          </div>
        </div>

        <div class="rounded-2xl border border-white/10 bg-surface p-6 flex flex-col justify-between hover:border-coral/40 transition-colors">
          <div>
            <span class="inline-block px-2.5 py-1 rounded-md bg-white/10 text-offwhite text-xs font-semibold mb-4">Editorial</span>
            <h3 class="font-display font-bold text-xl text-offwhite mb-2">Book &amp; Print Layout</h3>
            <p class="text-sm text-offwhite/65 leading-relaxed">
              Cover design and structured interior layout for published works including the <em class="text-offwhite">PRIME Academy</em> entrepreneurship book and <em class="text-offwhite">Les 12 P</em>.
            </p>
          </div>
        </div>

        <div class="rounded-2xl border border-white/10 bg-surface p-6 flex flex-col justify-between hover:border-lime/40 transition-colors">
          <div>
            <span class="inline-block px-2.5 py-1 rounded-md bg-white/10 text-offwhite text-xs font-semibold mb-4">Toolstack</span>
            <h3 class="font-display font-bold text-xl text-offwhite mb-2">Creative Software</h3>
            <p class="text-sm text-offwhite/65 leading-relaxed">
              Daily fluency in <strong class="text-offwhite">Adobe Photoshop</strong>, <strong class="text-offwhite">InDesign</strong>, <strong class="text-offwhite">Canva</strong>, <strong class="text-offwhite">CapCut</strong> (motion &amp; reels), and <strong class="text-offwhite">Blender</strong> (3D prototyping).
            </p>
          </div>
        </div>
      </div>
    </section>

    <!-- CONTACT / CTA FOOTER -->
    <footer id="contact" class="max-w-7xl mx-auto px-5 sm:px-8 pt-16 pb-20 border-t border-white/10">
      <div class="rounded-3xl border border-white/10 bg-gradient-to-br from-surface via-card to-surface p-8 sm:p-14 text-center sm:text-left flex flex-col lg:flex-row lg:items-center justify-between gap-8 relative overflow-hidden">
        <div class="absolute -bottom-24 -right-24 w-72 h-72 bg-coral/15 rounded-full blur-[100px] pointer-events-none"></div>

        <div class="relative z-10 max-w-2xl">
          <p class="text-xs uppercase tracking-[0.2em] text-lime font-semibold mb-3">Ready to collaborate?</p>
          <h2 class="font-display font-extrabold text-3xl sm:text-5xl tracking-tight leading-tight text-offwhite">
            Let’s build something <span class="text-coral">unforgettable.</span>
          </h2>
          <p class="mt-4 text-sm sm:text-base text-offwhite/65">
            Available for graphic design roles, brand campaigns, presentation decks, and creative freelance projects worldwide.
          </p>
        </div>

        <div class="relative z-10 flex flex-col sm:flex-row lg:flex-col gap-3 shrink-0">
          <button id="copyEmailBtn"
                  class="px-6 py-3.5 rounded-full bg-lime text-studio font-semibold text-sm hover:bg-offwhite transition-all flex items-center justify-center gap-2 cursor-pointer">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M8 16H6a2 2 0 01-2-2V6a2 2 0 012-2h8a2 2 0 012 2v2m-6 12h8a2 2 0 002-2v-8a2 2 0 00-2-2h-8a2 2 0 00-2 2v8a2 2 0 002 2z"/>
            </svg>
            <span>simonmomoh02@gmail.com</span>
          </button>

          <a href="tel:+2348109680709"
             class="px-6 py-3.5 rounded-full border border-white/15 bg-white/5 text-offwhite font-medium text-sm hover:border-coral hover:text-coral transition-all text-center">
            +234 810 968 0709
          </a>

          <a href="https://drive.google.com/drive/folders/1Kf9aUU1ChauuQEdjwEbOe-9KpFaPqpvA?usp=drive_link" target="_blank" rel="noopener noreferrer"
             class="px-6 py-3 rounded-full text-xs text-offwhite/60 hover:text-lime transition-colors text-center underline underline-offset-4">
            View Full Google Drive Archive ↗
          </a>
        </div>
      </div>

      <div class="mt-10 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-offwhite/45">
        <span>© 2026 Simon Momoh. Designed &amp; curated in Ile-Ife, Nigeria.</span>
        <span>Civil Engineering (OAU) × Creative Graphic Design</span>
      </div>
    </footer>
  </main>

  <!-- FULL-SCREEN LIGHTBOX MODAL -->
  <div id="lightboxModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/90 backdrop-blur-md p-4 sm:p-8" role="dialog" aria-modal="true">
    <div class="modal-animate relative w-full max-w-5xl rounded-3xl border border-white/15 bg-surface overflow-hidden shadow-2xl grid grid-cols-1 lg:grid-cols-12 max-h-[90vh]">
      <!-- Close Button -->
      <button id="closeModalBtn" aria-label="Close modal"
              class="absolute top-4 right-4 z-20 w-10 h-10 rounded-full bg-black/60 border border-white/15 text-offwhite hover:bg-coral hover:border-coral transition-all flex items-center justify-center cursor-pointer">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/>
        </svg>
      </button>

      <!-- Media Preview Side -->
      <div class="lg:col-span-7 bg-studio flex items-center justify-center p-4 sm:p-6 min-h-[280px] sm:min-h-[420px] max-h-[60vh] lg:max-h-[85vh] overflow-hidden relative">
        <img id="modalImg" src="" alt="" class="max-h-full max-w-full object-contain rounded-xl shadow-lg" />
        <!-- Google Drive Official Embed Player (works reliably for Drive videos) -->
        <iframe
          id="modalVideoFrame"
          src=""
          class="hidden w-full h-[360px] sm:h-[460px] rounded-xl border-0 shadow-lg"
          allow="autoplay; fullscreen"
          allowfullscreen
        ></iframe>
        <!-- Local MP4 player (used only if item.localVideo is set) -->
        <video
          id="modalLocalVideo"
          src=""
          controls
          playsinline
          class="hidden max-h-full max-w-full rounded-xl shadow-lg"
        ></video>
        <div id="modalFallback" class="hidden w-full h-full min-h-[300px] rounded-xl flex-col items-center justify-center p-8 text-center border border-white/10">
          <span id="modalFallbackBadge" class="px-3 py-1 rounded-full text-xs font-semibold uppercase tracking-wider mb-4"></span>
          <h4 id="modalFallbackTitle" class="font-display font-bold text-2xl sm:text-3xl text-offwhite leading-tight"></h4>
          <p class="mt-3 text-xs text-offwhite/60">Preview restricted in browser — click below to open original in Google Drive</p>
        </div>
      </div>

      <!-- Details Side -->
      <div class="lg:col-span-5 p-6 sm:p-8 flex flex-col justify-between bg-surface overflow-y-auto">
        <div>
          <div class="flex items-center gap-2 mb-4">
            <span id="modalCategory" class="px-3 py-1 rounded-full text-xs font-semibold bg-coral/15 text-coral"></span>
            <span id="modalDate" class="text-xs text-offwhite/50"></span>
          </div>
          <h3 id="modalTitle" class="font-display font-bold text-2xl sm:text-3xl text-offwhite leading-snug"></h3>
          <p id="modalDesc" class="mt-4 text-sm sm:text-base text-offwhite/75 leading-relaxed"></p>
        </div>

        <div class="mt-8 pt-6 border-t border-white/10 flex flex-col gap-3">
          <a id="modalDriveLink" href="#" target="_blank" rel="noopener noreferrer"
             class="w-full py-3.5 px-5 rounded-full bg-lime text-studio font-semibold text-sm hover:bg-offwhite transition-all flex items-center justify-center gap-2">
            <span>Open Original in Google Drive</span>
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14"/>
            </svg>
          </a>
          <p class="text-[11px] text-offwhite/40 text-center">Press Esc or click outside to close</p>
        </div>
      </div>
    </div>
  </div>

  <!-- TOAST NOTIFICATION -->
  <div id="toast" class="fixed bottom-6 left-1/2 -translate-x-1/2 z-50 px-5 py-3 rounded-full bg-offwhite text-studio font-semibold text-xs sm:text-sm shadow-2xl transition-all duration-300 opacity-0 translate-y-4 pointer-events-none flex items-center gap-2">
    <svg class="w-4 h-4 text-emerald-600" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
      <path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7"/>
    </svg>
    <span>Email copied to clipboard!</span>
  </div>

  <script>
    // Curated Portfolio Works Data
    const portfolioItems = [
      {
        id: '1h-nJJu1B-NVxgCU-Fg8617uQqYgayHHa',
        title: 'Cultural Sunday: Joyful Noise',
        category: 'Event Flyers',
        date: 'Mar 2026',
        desc: 'Energetic cultural celebration poster with festive color direction.',
        accent: 'from-orange-900/80 via-rose-900/60 to-studio'
      },
      {
        id: '1ums-k905f8Oi4W84hqz526y1SnTWh3A4',
        title: "Love Sunday: Redefined by God's Love",
        category: 'Event Flyers',
        date: 'Feb 2026',
        desc: 'Warm editorial flyer highlighting relationships and guest minister Pst. Muyiwa Egbewale.',
        accent: 'from-rose-900/80 via-pink-950/60 to-studio'
      },
      {
        id: '1U6gd4NpRlLtr5MVFaI6MXABtfmXwFl_u',
        title: 'Academic Summit: The Restored Generation',
        category: 'Academic & Orientation',
        date: 'Dec 2026',
        desc: 'Bold promotional flyer for the CWCR OAU Academic Summit under Freshers Week.',
        accent: 'from-indigo-900/80 via-violet-950/70 to-studio'
      },
      {
        id: '1sAiWDwWbuORaC_VAasmA5KhkpPRNgQm3',
        title: "International Women's Day '26",
        category: 'Seasonal & Tribute',
        date: 'Mar 2026',
        desc: 'Uplifting tribute poster celebrating the women of CWCR.',
        accent: 'from-fuchsia-900/80 via-purple-950/60 to-studio'
      },
      {
        id: '1Cp813IJK_NbYxKIqJVNw3vi7zHU8i9rg',
        title: 'Dental Induction Tribute: Dr. Oluwagbenga Asalu',
        category: 'Seasonal & Tribute',
        date: 'May 2026',
        desc: 'Prestigious academic milestone & congratulatory portrait card.',
        accent: 'from-slate-800/90 via-blue-950/70 to-studio'
      },
      {
        id: '1vms4wIrWQVxPdoIFLsBNddou1kZJRG6x',
        title: 'Christmas Carol: Thy Kingdom Come',
        category: 'Event Flyers',
        date: 'Dec 2026',
        desc: 'Vibrant holiday event poster featuring choir ministration, spoken word, and drama details.',
        accent: 'from-red-900/80 via-amber-900/60 to-studio'
      },
      {
        id: '1nLDBAMBcI336QWfccEUp8ZGwgbFdyt1n',
        title: 'The Tradition Beauty Awards — Magazine Cover',
        category: 'Branding & Merch',
        date: 'Dec 2026',
        desc: 'Editorial magazine cover layout highlighting fashion, culture, and visual hierarchy.',
        accent: 'from-amber-900/80 via-zinc-900/70 to-studio'
      },
      {
        id: '1BX53ipNsVMPK-NhAXLuIbk1cuMYzhCD_',
        title: 'Carol Sunday Programme Guide',
        category: 'Event Flyers',
        date: 'Dec 2026',
        desc: 'Dual-service schedule flyer for morning and main carol services.',
        accent: 'from-amber-900/80 via-stone-900/70 to-studio'
      },
      {
        id: '1z5GTvECU2V6X_xL4l7hHCo5KAgCHIE5J',
        title: "FYB Thanksgiving Service '26",
        category: 'Event Flyers',
        date: 'Aug 2026',
        desc: 'Celebratory brass-and-confetti themed flyer honoring graduating seniors.',
        accent: 'from-yellow-900/80 via-amber-950/70 to-studio'
      },
      {
        id: '1mo9FTHF21Ov7xaaFUsUlUtMSOYfUSlJ-',
        title: "Sunday Service Invitation — Aug '26",
        category: 'Event Flyers',
        date: 'Aug 2026',
        desc: 'Magazine-style Sunday worship poster with crisp typography.',
        accent: 'from-indigo-900/80 via-slate-900/70 to-studio'
      },
      {
        id: '1X9wsXQVAJK4b0fLGvRZicDsbyM8dKJNu',
        title: 'Prayer Sunday: Men Ought Always to Pray',
        category: 'Event Flyers',
        date: 'Dec 2026',
        desc: 'Bold, atmospheric service flyer referencing Luke 18:1.',
        accent: 'from-purple-900/80 via-slate-900/70 to-studio'
      },
      {
        id: '1ufkkv39CL7hU8KAdunIE50z9lVs0Twm5',
        title: "Beyond the Admission Letter (FOP '26)",
        category: 'Academic & Orientation',
        date: 'Oct 2026',
        desc: "Multi-speaker panel flyer for Freshers' Orientation Programme 2026.",
        accent: 'from-sky-900/80 via-blue-950/70 to-studio'
      },
      {
        id: '1fqbkEbBK0cbwZzG__L9NnzWx5dKM7Fr3',
        title: 'Building a Strong CGPA Quote Card',
        category: 'Academic & Orientation',
        date: 'Oct 2026',
        desc: 'Editorial quote graphic featuring Sister Mary Ibitayo for 100L students.',
        accent: 'from-teal-900/80 via-emerald-950/60 to-studio'
      },
      {
        id: '1duWJu_yxKYJczgCtV4mKUpMJLhZx5Krz',
        title: "FOP '26 Call for Sponsorship",
        category: 'Academic & Orientation',
        date: 'Sep 2026',
        desc: 'Clean partnership and bank-detail card designed for fundraising outreach.',
        accent: 'from-cyan-900/80 via-slate-900/70 to-studio'
      },
      {
        id: '1d2ZsRy4yCOis5UbFn2-MHZujKd6U_E7b',
        title: 'Royal Family Custom Apparel Design',
        category: 'Branding & Merch',
        date: 'Nov 2026',
        desc: 'Long-sleeve jersey & crest graphic identity mockup.',
        accent: 'from-violet-900/80 via-indigo-950/70 to-studio'
      },
      {
        id: '1koq2Hsx31F3piQGuFvBMVJ6hX5Z5eRk0',
        title: 'Campus Welcome & Support Card',
        category: 'Branding & Merch',
        date: 'Nov 2026',
        desc: 'Warm, approachable fresher support banner ("You Are Not Alone").',
        accent: 'from-emerald-900/80 via-teal-950/70 to-studio'
      },
      {
        id: '1GPlmNjqQYHDMPKzOKc0V_ZOXiZkGiAs_',
        title: 'Sunday Service Transit & Pickup Guide',
        category: 'Branding & Merch',
        date: 'Nov 2026',
        desc: 'Clean informational bus-pickup flyer covering Anglomoz, Awo, Moremi & Faj.',
        accent: 'from-amber-900/70 via-zinc-900/70 to-studio'
      },
      {
        id: '1t6P7PVERHyr9ejbl6Lqg1Fpxqmp_qaI2',
        title: "Nigeria Independence Day '65",
        category: 'Seasonal & Tribute',
        date: 'Oct 2026',
        desc: 'Patriotic seasonal greeting graphic celebrating peace, unity, and prosperity.',
        accent: 'from-green-900/85 via-emerald-950/70 to-studio'
      },
      {
        id: '15EayLUvvHQvBDWO0h2Gt_rg_n5AWFntU',
        title: 'Welcome to December',
        category: 'Seasonal & Tribute',
        date: 'Dec 2026',
        desc: 'Festive new-month social graphic.',
        accent: 'from-red-950/85 via-rose-900/60 to-studio'
      },
      {
        id: '1F2k1G1CubTKDrSK-_OWtJOrkmgXG-Jnz',
        title: 'Welcome to September: Mighty Works',
        category: 'Seasonal & Tribute',
        date: 'Sep 2026',
        desc: 'Celebratory new-month poster with sparkling typography.',
        accent: 'from-amber-900/80 via-yellow-950/60 to-studio'
      },
      {
        id: '1YCqNSj66xQ_EenJb09BeRqDeTaanW7YT',
        title: '7 Days Household Fasting & Prayer',
        category: 'Event Flyers',
        date: 'Dec 2026',
        desc: 'Focused, high-contrast spiritual campaign flyer.',
        accent: 'from-zinc-800/90 via-stone-900/80 to-studio'
      },
      {
        id: '1rS7A0T3yxTMSoo4w6AIlGG-GioZSSjlX',
        title: "Sunday Service Spotlight — June '26",
        category: 'Event Flyers',
        date: 'Jun 2026',
        desc: 'High-energy crowd-focused service invitation.',
        accent: 'from-orange-900/80 via-amber-950/70 to-studio'
      }
    ];

    // Works locked permanently at the top (in exact display order)
    const PINNED_IDS = [
      '1h-nJJu1B-NVxgCU-Fg8617uQqYgayHHa', // Cultural Sunday: Joyful Noise
      '1ums-k905f8Oi4W84hqz526y1SnTWh3A4', // Love Sunday: Redefined by God's Love
      '1U6gd4NpRlLtr5MVFaI6MXABtfmXwFl_u', // Academic Summit (The Restored Generation)
      '1sAiWDwWbuORaC_VAasmA5KhkpPRNgQm3', // International Women's Day '26
      '1Cp813IJK_NbYxKIqJVNw3vi7zHU8i9rg', // Dental Induction Tribute: Dr. Oluwagbenga Asalu
      '1vms4wIrWQVxPdoIFLsBNddou1kZJRG6x', // Christmas Carol: Thy Kingdom Come
      '1nLDBAMBcI336QWfccEUp8ZGwgbFdyt1n', // Magazine Cover
    ];

    const galleryGrid = document.getElementById('galleryGrid');
    const filterButtons = document.querySelectorAll('.filter-btn');
    const lightboxModal = document.getElementById('lightboxModal');
    const closeModalBtn = document.getElementById('closeModalBtn');
    const modalImg = document.getElementById('modalImg');
    const modalVideoFrame = document.getElementById('modalVideoFrame');
    const modalLocalVideo = document.getElementById('modalLocalVideo');
    const modalFallback = document.getElementById('modalFallback');
    const modalFallbackBadge = document.getElementById('modalFallbackBadge');
    const modalFallbackTitle = document.getElementById('modalFallbackTitle');
    const modalCategory = document.getElementById('modalCategory');
    const modalDate = document.getElementById('modalDate');
    const modalTitle = document.getElementById('modalTitle');
    const modalDesc = document.getElementById('modalDesc');
    const modalDriveLink = document.getElementById('modalDriveLink');
    const copyEmailBtn = document.getElementById('copyEmailBtn');
    const toast = document.getElementById('toast');

    function renderGallery(filter = 'All') {
      const items = (filter === 'All'
        ? [...portfolioItems]
        : portfolioItems.filter(item => item.category === filter)
      ).sort((a, b) => {
        const aIdx = PINNED_IDS.indexOf(a.id);
        const bIdx = PINNED_IDS.indexOf(b.id);
        if (aIdx === -1 && bIdx === -1) return 0;
        if (aIdx === -1) return 1;
        if (bIdx === -1) return -1;
        return aIdx - bIdx;
      });

      galleryGrid.innerHTML = items.map(item => `
        <article class="work-card group rounded-2xl border border-white/10 bg-card overflow-hidden cursor-pointer flex flex-col"
                 data-id="${item.id}">
          <div class="relative aspect-[4/5] w-full overflow-hidden bg-gradient-to-br ${item.accent}">
            ${item.localVideo ? `
              <video
                src="${item.localVideo}"
                poster="https://drive.google.com/thumbnail?id=${item.id}&sz=w800"
                muted
                loop
                playsinline
                preload="metadata"
                class="video-preview w-full h-full object-cover"
              ></video>
              <span class="absolute top-3 right-3 px-2 py-0.5 rounded-full bg-black/70 text-[10px] font-semibold uppercase tracking-wider text-lime border border-white/15">
                Video
              </span>
            ` : `
              <img
                src="https://drive.google.com/thumbnail?id=${item.id}&sz=w800"
                alt="${item.title}"
                loading="lazy"
                class="w-full h-full object-cover"
                onerror="this.style.display='none'; this.nextElementSibling.classList.remove('hidden');"
              />
              ${item.isVideo ? `
                <div class="absolute inset-0 flex items-center justify-center pointer-events-none">
                  <span class="w-12 h-12 rounded-full bg-black/65 border border-white/25 backdrop-blur-sm flex items-center justify-center text-lime shadow-lg group-hover:scale-110 transition-transform">
                    <svg class="w-5 h-5 ml-0.5" fill="currentColor" viewBox="0 0 24 24">
                      <path d="M8 5v14l11-7z"/>
                    </svg>
                  </span>
                </div>
                <span class="absolute top-3 right-3 px-2 py-0.5 rounded-full bg-black/70 text-[10px] font-semibold uppercase tracking-wider text-lime border border-white/15">
                  Video
                </span>
              ` : ''}
            `}
            <!-- Stylish typographic poster fallback if Drive blocks embedding -->
            <div class="hidden absolute inset-0 flex flex-col justify-between p-5 bg-gradient-to-br ${item.accent}">
              <div class="flex items-center justify-between">
                <span class="px-2.5 py-1 rounded-full bg-white/10 backdrop-blur-sm text-[10px] font-semibold uppercase tracking-wider text-offwhite/90">
                  ${item.category}
                </span>
                <span class="text-[11px] text-offwhite/60">${item.date}</span>
              </div>
              <div>
                <div class="w-8 h-0.5 bg-lime mb-3"></div>
                <h4 class="font-display font-bold text-xl leading-tight text-offwhite">${item.title}</h4>
              </div>
              <div class="text-[11px] text-offwhite/50 flex items-center gap-1">
                <span>Click to inspect</span> →
              </div>
            </div>

            <!-- Hover Overlay -->
            <div class="absolute inset-0 bg-gradient-to-t from-black/80 via-black/15 to-transparent opacity-0 group-hover:opacity-100 transition-opacity duration-300 flex items-end p-4">
              <span class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-full bg-lime text-studio text-xs font-semibold">
                ${item.isVideo || item.localVideo ? 'Play Video' : 'View Project'}
                <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M7 17L17 7M7 7h10v10"/>
                </svg>
              </span>
            </div>
          </div>

          <div class="p-4 flex-1 flex flex-col justify-between">
            <div>
              <div class="flex items-center justify-between gap-2 mb-1.5">
                <span class="text-[11px] font-medium text-coral truncate">${item.category}</span>
                <span class="text-[11px] text-offwhite/45 shrink-0">${item.date}</span>
              </div>
              <h3 class="font-display font-bold text-base text-offwhite leading-snug group-hover:text-lime transition-colors">
                ${item.title}
              </h3>
            </div>
          </div>
        </article>
      `).join('');

      // Attach click listeners for lightbox + hover playback for local MP4s
      document.querySelectorAll('.work-card').forEach(card => {
        card.addEventListener('click', () => {
          const item = portfolioItems.find(p => p.id === card.dataset.id);
          if (item) openModal(item);
        });

        const video = card.querySelector('video.video-preview');
        if (video) {
          card.addEventListener('mouseenter', () => {
            video.play().catch(() => {});
          });
          card.addEventListener('mouseleave', () => {
            video.pause();
            video.currentTime = 0;
          });
        }
      });

      // Mobile / Touch: autoplay muted local MP4s when scrolled into view
      if ('IntersectionObserver' in window) {
        const observer = new IntersectionObserver((entries) => {
          entries.forEach(entry => {
            const video = entry.target;
            if (entry.isIntersecting) {
              video.play().catch(() => {});
            } else {
              video.pause();
            }
          });
        }, { threshold: 0.55 });

        document.querySelectorAll('video.video-preview').forEach(v => observer.observe(v));
      }
    }

    function openModal(item) {
      modalCategory.textContent = item.category;
      modalDate.textContent = item.date;
      modalTitle.textContent = item.title;
      modalDesc.textContent = item.desc;
      modalDriveLink.href = `https://drive.google.com/file/d/${item.id}/view?usp=drivesdk`;

      // Reset all media views
      modalImg.style.display = 'none';
      modalVideoFrame.classList.add('hidden');
      modalVideoFrame.src = '';
      modalLocalVideo.pause();
      modalLocalVideo.classList.add('hidden');
      modalLocalVideo.src = '';
      modalFallback.classList.add('hidden');
      modalFallback.classList.remove('flex');

      if (item.localVideo) {
        modalLocalVideo.classList.remove('hidden');
        modalLocalVideo.src = item.localVideo;
        modalLocalVideo.poster = `https://drive.google.com/thumbnail?id=${item.id}&sz=w1200`;
        modalLocalVideo.play().catch(() => {});
      } else if (item.isVideo) {
        // Official Google Drive embed player — plays cleanly without CORS errors
        modalVideoFrame.classList.remove('hidden');
        modalVideoFrame.src = `https://drive.google.com/file/d/${item.id}/preview`;
      } else {
        modalImg.style.display = 'block';
        modalImg.src = `https://drive.google.com/thumbnail?id=${item.id}&sz=w1200`;
        modalImg.alt = item.title;

        modalImg.onerror = () => {
          modalImg.style.display = 'none';
          modalFallback.className = `flex w-full h-full min-h-[300px] rounded-xl flex-col items-center justify-center p-8 text-center border border-white/10 bg-gradient-to-br ${item.accent}`;
          modalFallbackBadge.textContent = `${item.category} • ${item.date}`;
          modalFallbackBadge.className = 'px-3 py-1 rounded-full text-xs font-semibold uppercase tracking-wider mb-4 bg-white/10 text-lime';
          modalFallbackTitle.textContent = item.title;
        };
      }

      lightboxModal.classList.remove('hidden');
      lightboxModal.classList.add('flex');
      document.body.style.overflow = 'hidden';
    }

    function closeModal() {
      modalVideoFrame.src = '';
      modalLocalVideo.pause();
      modalLocalVideo.src = '';
      lightboxModal.classList.add('hidden');
      lightboxModal.classList.remove('flex');
      document.body.style.overflow = '';
    }

    // Filter button events
    filterButtons.forEach(btn => {
      btn.addEventListener('click', () => {
        filterButtons.forEach(b => b.classList.remove('active'));
        btn.classList.add('active');
        renderGallery(btn.dataset.filter);
      });
    });

    // Modal close events
    closeModalBtn.addEventListener('click', closeModal);
    lightboxModal.addEventListener('click', (e) => {
      if (e.target === lightboxModal) closeModal();
    });
    document.addEventListener('keydown', (e) => {
      if (e.key === 'Escape' && !lightboxModal.classList.contains('hidden')) closeModal();
    });

    // One-click email copy with toast
    copyEmailBtn.addEventListener('click', () => {
      const email = 'simonmomoh02@gmail.com';
      const tempInput = document.createElement('input');
      tempInput.value = email;
      document.body.appendChild(tempInput);
      tempInput.select();
      try {
        document.execCommand('copy');
      } catch (err) {}
      document.body.removeChild(tempInput);

      toast.classList.remove('opacity-0', 'translate-y-4', 'pointer-events-none');
      setTimeout(() => {
        toast.classList.add('opacity-0', 'translate-y-4', 'pointer-events-none');
      }, 2400);
    });

    // === LIVE GOOGLE DRIVE AUTO-SYNC ===
    const DRIVE_FOLDER_ID = '1Kf9aUU1ChauuQEdjwEbOe-9KpFaPqpvA';
    const DRIVE_API_KEY = 'AIzaSyBg8KBq9TGzkV2p3cAa5zih2P0ugzjGaYA';

    const FALLBACK_ACCENTS = [
      'from-coral/60 via-zinc-900/80 to-studio',
      'from-lime/30 via-slate-900/80 to-studio',
      'from-indigo-900/80 via-slate-900/70 to-studio',
      'from-amber-900/80 via-stone-900/70 to-studio'
    ];

    function formatFileTitle(filename) {
      return filename
        .replace(/\.[^/.]+$/, '') // strip file extension (.png, .jpg, .mp4, etc.)
        .replace(/[_-]+/g, ' ')   // replace underscores/dashes with spaces
        .trim();
    }

    function formatDriveDate(isoString) {
      if (!isoString) return '2026';
      const d = new Date(isoString);
      return d.toLocaleDateString('en-US', { month: 'short', year: 'numeric' });
    }

    async function syncDrivePortfolio() {
      // Render curated items immediately so the page feels instant
      renderGallery('All');

      try {
        const query = encodeURIComponent(`'${DRIVE_FOLDER_ID}' in parents and trashed = false`);
        const fields = encodeURIComponent('files(id,name,mimeType,createdTime,modifiedTime)');
        const url = `https://www.googleapis.com/drive/v3/files?q=${query}&orderBy=createdTime%20desc&pageSize=100&fields=${fields}&key=${DRIVE_API_KEY}`;

        const res = await fetch(url);
        if (!res.ok) throw new Error(`Drive API error: ${res.status}`);
        const data = await res.json();
        if (!data.files || !data.files.length) return;

        // Track IDs already in your curated list so we don't duplicate them
        const existingIds = new Set(portfolioItems.map(item => item.id));
        const newItems = [];

        data.files.forEach((file, index) => {
          if (file.mimeType === 'application/vnd.google-apps.folder') return;
          if (existingIds.has(file.id)) return;

          const isVideo = Boolean(file.mimeType && file.mimeType.startsWith('video/'));

          newItems.push({
            id: file.id,
            title: formatFileTitle(file.name),
            category: isVideo ? 'Motion & Reels' : 'Event Flyers',
            date: formatDriveDate(file.createdTime || file.modifiedTime),
            desc: isVideo
              ? 'Motion graphic / video project synced live from Google Drive.'
              : 'Newly uploaded project synced live from Google Drive.',
            accent: FALLBACK_ACCENTS[index % FALLBACK_ACCENTS.length],
            isVideo
          });
        });

        if (newItems.length > 0) {
          portfolioItems.unshift(...newItems);

          const countAll = document.getElementById('count-All');
          if (countAll) countAll.textContent = `(${portfolioItems.length})`;

          const activeBtn = document.querySelector('.filter-btn.active');
          renderGallery(activeBtn ? activeBtn.dataset.filter : 'All');
        }
      } catch (err) {
        console.warn('Google Drive live sync skipped:', err);
      }
    }

    syncDrivePortfolio();
  </script>
</body>
</html>
