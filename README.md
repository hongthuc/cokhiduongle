<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0" />
  <title>Cơ Khí DƯƠNG LỄ - Gia Công Cơ Khí, Cửa Cổng Sắt, Mái Che, Nhà Thép Tại Đà Nẵng | cokhiduongle.com</title>
  <meta name="description" content="Cơ Khí DƯƠNG LỄ Đà Nẵng chuyên thiết kế, gia công và thi công cửa cổng sắt nghệ thuật, mái che, khung nhà xưởng, cầu thang, lan can, hàng rào và cơ khí dân dụng theo yêu cầu. Hotline: 0765.255.557." />

  <!-- Open Graph / Thumbnail chia sẻ link là ảnh Logo trang web -->
  <meta property="og:type" content="website" />
  <meta property="og:site_name" content="Cơ Khí DƯƠNG LỄ" />
  <meta property="og:url" content="https://cokhiduongle.com/" />
  <meta property="og:title" content="Cơ Khí DƯƠNG LỄ - Thi Công Cơ Khí Chuyên Nghiệp Tại Đà Nẵng" />
  <meta property="og:description" content="Chuyên Cửa & Cổng Cơ Khí, Mái Che & Nhà Thép Tiền Chế, Cầu Thang & Lan Can, Hàng Rào & Cơ Khí Theo Yêu Cầu tại Đà Nẵng. Hotline: 0765.255.557." />
  <meta property="og:image" content="https://lh3.googleusercontent.com/d/1m9Y2UKnqo_qSO-9V9GCJE2WeVud4MhXR=w1200" />
  <meta property="og:image:alt" content="Logo Cơ Khí DƯƠNG LỄ" />
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:image" content="https://lh3.googleusercontent.com/d/1m9Y2UKnqo_qSO-9V9GCJE2WeVud4MhXR=w1200" />
  <link rel="icon" type="image/png" href="https://lh3.googleusercontent.com/d/1m9Y2UKnqo_qSO-9V9GCJE2WeVud4MhXR=w128" />

  <!-- Fonts: Inter chuẩn Flatsome hiện đại -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />

  <!-- Font Awesome Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" />

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', '-apple-system', 'sans-serif'],
          },
          colors: {
            brand: {
              primary: 'var(--brand-primary)',
              dark: 'var(--brand-dark)',
              light: 'var(--brand-light)',
              accent: 'var(--brand-accent)',
              accentHover: 'var(--brand-accent-hover)',
            }
          }
        }
      }
    };
  </script>

  <style>
    /* ============================================================
       MÀU SẮC CHỦ ĐẠO THEO LOGO CƠ KHÍ DƯƠNG LỄ (Dễ tùy chỉnh Flatsome)
       Bạn chỉ cần đổi mã màu ở đây nếu muốn khớp 100% sắc độ logo
    ============================================================ */
    :root {
      --brand-primary: #14365D;      /* Xanh thép công nghiệp chủ đạo */
      --brand-dark: #0D2440;         /* Xanh đậm footer & menu hover */
      --brand-light: #EFF5FB;        /* Nền nhạt đồng bộ */
      --brand-accent: #D97706;       /* Cam vàng cơ khí nổi bật */
      --brand-accent-hover: #B45309; /* Cam đậm khi hover */
      --sale-badge: #DC2626;         /* Đỏ hiển thị % giảm giá */
    }

    *, *::before, *::after {
      box-sizing: border-box;
    }

    html {
      scroll-behavior: smooth;
      width: 100%;
      max-width: 100%;
      overflow-x: hidden;
    }

    body {
      margin: 0;
      padding: 0;
      width: 100%;
      max-width: 100%;
      overflow-x: hidden;
      font-family: 'Inter', system-ui, -apple-system, sans-serif;
      color: #1E293B;
      background-color: #FFFFFF;
      -webkit-font-smoothing: antialiased;
    }

    /* Chiều ngang chuẩn 95% trên máy tính, full gọn gàng trên điện thoại */
    .site-container {
      width: 100%;
      max-width: 100%;
      margin-left: auto;
      margin-right: auto;
      padding-left: 12px;
      padding-right: 12px;
    }

    @media (min-width: 1024px) {
      .site-container {
        width: 95%;
        max-width: 95%;
        padding-left: 0;
        padding-right: 0;
      }
    }

    /* Dropdown Menu chuẩn Flatsome */
    .nav-dropdown {
      opacity: 0;
      visibility: hidden;
      transform: translateY(6px);
      transition: opacity 0.18s ease, transform 0.18s ease, visibility 0.18s ease;
    }

    .nav-item:hover .nav-dropdown,
    .nav-item:focus-within .nav-dropdown {
      opacity: 1;
      visibility: visible;
      transform: translateY(0);
    }

    /* Banner Slider 2 ảnh kích thước bằng nhau tuyệt đối */
    .hero-track {
      display: flex;
      transition: transform 0.55s cubic-bezier(0.25, 0.8, 0.25, 1);
      width: 100%;
    }

    .hero-slide {
      min-width: 100%;
      width: 100%;
      flex-shrink: 0;
    }

    /* Hiệu ứng rung nhẹ cho nút Hotline nổi */
    @keyframes phonePulse {
      0%, 100% { box-shadow: 0 0 0 0 rgba(220, 38, 38, 0.55); }
      70% { box-shadow: 0 0 0 12px rgba(220, 38, 38, 0); }
    }

    .hotline-pulse {
      animation: phonePulse 2s infinite;
    }

    /* Ẩn thanh cuộn phụ nhưng vẫn cuộn mượt */
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }
  </style>

  <!-- Helper fallback ảnh Google Drive đảm bảo luôn hiển thị -->
  <script>
    function handleDriveImgError(img, fileId, fallbackText) {
      const step = parseInt(img.dataset.fallbackStep || '0', 10);
      if (step === 0) {
        img.dataset.fallbackStep = '1';
        img.src = 'https://drive.google.com/thumbnail?id=' + fileId + '&sz=w1000';
      } else if (step === 1) {
        img.dataset.fallbackStep = '2';
        img.src = 'https://drive.google.com/uc?export=view&id=' + fileId;
      } else {
        img.onerror = null;
        img.src = 'https://placehold.co/600x450/14365D/FFFFFF?text=' + encodeURIComponent(fallbackText || 'Co+Khi+Duong+Le');
      }
    }
  </script>
</head>

<body class="bg-white text-slate-800">

  <!-- ============================================================
       HEADER PHONG CÁCH FLATSOME (2 HÀNG GỌN GÀNG - KHÔNG TRÀN VIỀN)
       Hàng 1: Logo gọn nhỏ | Ô tìm kiếm | Giỏ hàng (Không nút gọi ngay)
       Hàng 2: Danh mục trang web viết liền 1 dòng, chữ gọn đẹp
  ============================================================ -->
  <header class="sticky top-0 z-40 bg-white border-b border-slate-200 shadow-sm w-full">
    <!-- HÀNG 1: Logo - Tìm kiếm - Giỏ hàng -->
    <div class="site-container py-2.5 sm:py-3">
      <div class="flex items-center justify-between gap-2 sm:gap-4">
        <!-- Nút mở menu trên điện thoại -->
        <button
          id="mobileMenuBtn"
          type="button"
          aria-label="Mở danh mục"
          class="lg:hidden inline-flex items-center justify-center w-10 h-10 rounded-lg border border-slate-200 text-slate-700 hover:bg-slate-100 shrink-0"
        >
          <i class="fa-solid fa-bars text-lg"></i>
        </button>

        <!-- Logo Cơ Khí DƯƠNG LỄ (chỉnh gọn nhỏ lại) -->
        <a href="#trang-chu" class="flex items-center gap-2.5 shrink-0 min-w-0">
          <img
            src="https://lh3.googleusercontent.com/d/1m9Y2UKnqo_qSO-9V9GCJE2WeVud4MhXR=w400"
            alt="Logo Cơ Khí DƯƠNG LỄ"
            onerror="handleDriveImgError(this, '1m9Y2UKnqo_qSO-9V9GCJE2WeVud4MhXR', 'DUONG+LE')"
            class="h-10 sm:h-11 w-auto max-w-[115px] sm:max-w-[135px] object-contain rounded-md"
          />
          <div class="hidden sm:flex flex-col leading-tight">
            <span class="text-sm md:text-base font-extrabold tracking-tight" style="color: var(--brand-primary);">
              CƠ KHÍ DƯƠNG LỄ
            </span>
            <span class="text-[11px] font-medium text-slate-500">
              cokhiduongle.com • Đà Nẵng
            </span>
          </div>
        </a>

        <!-- Ô Tìm kiếm trung tâm -->
        <div class="relative flex-1 max-w-xl mx-1 sm:mx-4">
          <form id="headerSearchForm" class="flex items-center w-full">
            <input
              id="headerSearchInput"
              type="text"
              autocomplete="off"
              placeholder="Tìm cửa cổng sắt, mái tôn, cầu thang..."
              class="w-full h-9 sm:h-10 pl-3.5 pr-10 text-xs sm:text-sm bg-slate-50 border border-slate-300 rounded-lg focus:outline-none focus:bg-white focus:border-slate-500 transition"
            />
            <button
              type="submit"
              aria-label="Tìm kiếm"
              class="absolute right-0 top-0 h-9 sm:h-10 w-9 sm:w-10 flex items-center justify-center rounded-r-lg text-white transition"
              style="background-color: var(--brand-primary);"
            >
              <i class="fa-solid fa-magnifying-glass text-xs sm:text-sm"></i>
            </button>
          </form>

          <!-- Gợi ý kết quả tìm kiếm trực tiếp -->
          <div
            id="searchResultsDropdown"
            class="hidden absolute left-0 right-0 top-full mt-1.5 bg-white border border-slate-200 rounded-xl shadow-xl z-50 max-h-80 overflow-y-auto"
          ></div>
        </div>

        <!-- Nút Giỏ hàng / Dự toán -->
        <button
          id="cartOpenBtn"
          type="button"
          class="relative inline-flex items-center gap-2 h-9 sm:h-10 px-3 sm:px-4 rounded-lg border border-slate-200 bg-slate-50 hover:bg-slate-100 text-slate-800 transition shrink-0"
        >
          <i class="fa-solid fa-cart-shopping text-sm sm:text-base" style="color: var(--brand-primary);"></i>
          <span class="hidden md:inline text-xs font-semibold">Giỏ hàng</span>
          <span
            id="cartCountBadge"
            class="inline-flex items-center justify-center min-w-[20px] h-5 px-1.5 text-[11px] font-bold text-white rounded-full"
            style="background-color: var(--brand-accent);"
          >0</span>
        </button>
      </div>
    </div>

    <!-- HÀNG 2: Thanh Danh Mục Máy Tính (Chữ nhỏ gọn, viết liền không xuống dòng tên danh mục) -->
    <nav aria-label="Danh mục chính" class="hidden lg:block w-full border-t border-slate-200" style="background-color: var(--brand-primary);">
      <div class="site-container">
        <ul class="flex flex-wrap items-center justify-center gap-x-1 xl:gap-x-1.5 gap-y-0.5 py-1 text-white">
          <li class="shrink-0">
            <a href="#trang-chu" class="block whitespace-nowrap px-2 xl:px-2.5 py-2 text-[11.5px] xl:text-[12.5px] font-semibold rounded-md hover:bg-white/15 transition">
              Trang chủ
            </a>
          </li>
          <li class="shrink-0">
            <a href="#gioi-thieu" class="block whitespace-nowrap px-2 xl:px-2.5 py-2 text-[11.5px] xl:text-[12.5px] font-semibold rounded-md hover:bg-white/15 transition">
              Giới thiệu
            </a>
          </li>

          <!-- Dropdown 1: Cửa & Cổng Cơ Khí -->
          <li class="nav-item relative shrink-0">
            <a href="#cat-cua-cong" class="inline-flex items-center gap-1 whitespace-nowrap px-2 xl:px-2.5 py-2 text-[11.5px] xl:text-[12.5px] font-semibold rounded-md hover:bg-white/15 transition">
              <span>Cửa &amp; Cổng Cơ Khí</span>
              <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
            </a>
            <div class="nav-dropdown absolute left-0 top-full pt-1 w-72 z-50">
              <ul class="bg-white text-slate-700 rounded-xl shadow-xl border border-slate-200 py-1.5 text-xs">
                <li>
                  <a href="#cat-cua-cong" onclick="highlightSubCategory('cua-cong-nghe-thuat')" class="block px-4 py-2.5 hover:bg-slate-50 hover:text-amber-700 font-medium border-b border-slate-100">
                    Cửa cổng sắt nghệ thuật
                  </a>
                </li>
                <li>
                  <a href="#cat-cua-cong" onclick="highlightSubCategory('cua-di-sat-hop')" class="block px-4 py-2.5 hover:bg-slate-50 hover:text-amber-700 font-medium border-b border-slate-100">
                    Cửa đi sắt hộp, cửa kính khung thép
                  </a>
                </li>
                <li>
                  <a href="#cat-cua-cong" onclick="highlightSubCategory('cua-cuon-cua-keo')" class="block px-4 py-2.5 hover:bg-slate-50 hover:text-amber-700 font-medium">
                    Cửa cuốn, cửa kéo
                  </a>
                </li>
              </ul>
            </div>
          </li>

          <!-- Dropdown 2: Mái Che & Khung Nhà Xưởng -->
          <li class="nav-item relative shrink-0">
            <a href="#cat-mai-che" class="inline-flex items-center gap-1 whitespace-nowrap px-2 xl:px-2.5 py-2 text-[11.5px] xl:text-[12.5px] font-semibold rounded-md hover:bg-white/15 transition">
              <span>Mái Che &amp; Khung Nhà Xưởng</span>
              <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
            </a>
            <div class="nav-dropdown absolute left-0 top-full pt-1 w-80 z-50">
              <ul class="bg-white text-slate-700 rounded-xl shadow-xl border border-slate-200 py-1.5 text-xs">
                <li>
                  <a href="#cat-mai-che" onclick="highlightSubCategory('mai-hien-mai-vom')" class="block px-4 py-2.5 hover:bg-slate-50 hover:text-amber-700 font-medium border-b border-slate-100">
                    Mái hiên, mái vòm, mái bạt kéo
                  </a>
                </li>
                <li>
                  <a href="#cat-mai-che" onclick="highlightSubCategory('mai-ton-chong-nong')" class="block px-4 py-2.5 hover:bg-slate-50 hover:text-amber-700 font-medium border-b border-slate-100">
                    Mái tôn chống nóng, mái kính lấy sáng khung sắt/thép
                  </a>
                </li>
                <li>
                  <a href="#cat-mai-che" onclick="highlightSubCategory('nha-khung-thep')" class="block px-4 py-2.5 hover:bg-slate-50 hover:text-amber-700 font-medium">
                    Thi công nhà khung thép dân dụng, nhà tiền chế nhỏ
                  </a>
                </li>
              </ul>
            </div>
          </li>

          <!-- Dropdown 3: Cầu Thang & Lan Can -->
          <li class="nav-item relative shrink-0">
            <a href="#cat-cau-thang" class="inline-flex items-center gap-1 whitespace-nowrap px-2 xl:px-2.5 py-2 text-[11.5px] xl:text-[12.5px] font-semibold rounded-md hover:bg-white/15 transition">
              <span>Cầu Thang &amp; Lan Can</span>
              <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
            </a>
            <div class="nav-dropdown absolute left-0 top-full pt-1 w-80 z-50">
              <ul class="bg-white text-slate-700 rounded-xl shadow-xl border border-slate-200 py-1.5 text-xs">
                <li>
                  <a href="#cat-cau-thang" onclick="highlightSubCategory('cau-thang-sat')" class="block px-4 py-2.5 hover:bg-slate-50 hover:text-amber-700 font-medium border-b border-slate-100">
                    Cầu thang sắt thoát hiểm, cầu thang xương cá
                  </a>
                </li>
                <li>
                  <a href="#cat-cau-thang" onclick="highlightSubCategory('lan-can-ban-cong')" class="block px-4 py-2.5 hover:bg-slate-50 hover:text-amber-700 font-medium">
                    Lan can ban công sắt mỹ thuật, lan can kính tay vịn thép/inox
                  </a>
                </li>
              </ul>
            </div>
          </li>

          <!-- Dropdown 4: Hàng Rào & Khung Bảo Vệ -->
          <li class="nav-item relative shrink-0">
            <a href="#cat-hang-rao" class="inline-flex items-center gap-1 whitespace-nowrap px-2 xl:px-2.5 py-2 text-[11.5px] xl:text-[12.5px] font-semibold rounded-md hover:bg-white/15 transition">
              <span>Hàng Rào &amp; Khung Bảo Vệ</span>
              <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
            </a>
            <div class="nav-dropdown absolute left-0 top-full pt-1 w-72 z-50">
              <ul class="bg-white text-slate-700 rounded-xl shadow-xl border border-slate-200 py-1.5 text-xs">
                <li>
                  <a href="#cat-hang-rao" onclick="highlightSubCategory('hang-rao-sat')" class="block px-4 py-2.5 hover:bg-slate-50 hover:text-amber-700 font-medium border-b border-slate-100">
                    Hàng rào sắt chống trộm, hàng rào nghệ thuật
                  </a>
                </li>
                <li>
                  <a href="#cat-hang-rao" onclick="highlightSubCategory('khung-bao-ve')" class="block px-4 py-2.5 hover:bg-slate-50 hover:text-amber-700 font-medium">
                    Khung bảo vệ cửa sổ, chuồng cọp ban công
                  </a>
                </li>
              </ul>
            </div>
          </li>

          <!-- Dropdown 5: Cơ Khí Dân Dụng Theo Yêu Cầu -->
          <li class="nav-item relative shrink-0">
            <a href="#cat-theo-yeu-cau" class="inline-flex items-center gap-1 whitespace-nowrap px-2 xl:px-2.5 py-2 text-[11.5px] xl:text-[12.5px] font-semibold rounded-md hover:bg-white/15 transition">
              <span>Cơ Khí Dân Dụng Theo Yêu Cầu</span>
              <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
            </a>
            <div class="nav-dropdown absolute right-0 top-full pt-1 w-80 z-50">
              <ul class="bg-white text-slate-700 rounded-xl shadow-xl border border-slate-200 py-1.5 text-xs">
                <li>
                  <a href="#cat-theo-yeu-cau" onclick="highlightSubCategory('ke-sat-ban-ghe')" class="block px-4 py-2.5 hover:bg-slate-50 hover:text-amber-700 font-medium border-b border-slate-100">
                    Gia công kệ sắt, bàn ghế khung sắt mặt gỗ, nội thất công nghiệp
                  </a>
                </li>
                <li>
                  <a href="#cat-theo-yeu-cau" onclick="highlightSubCategory('co-khi-ban-ve')" class="block px-4 py-2.5 hover:bg-slate-50 hover:text-amber-700 font-medium">
                    Các hạng mục cơ khí đặc thù khác theo bản vẽ kiến trúc sư/khách hàng
                  </a>
                </li>
              </ul>
            </div>
          </li>

          <li class="shrink-0">
            <a href="#cong-trinh" class="block whitespace-nowrap px-2 xl:px-2.5 py-2 text-[11.5px] xl:text-[12.5px] font-semibold rounded-md hover:bg-white/15 transition">
              Công trình
            </a>
          </li>
          <li class="shrink-0">
            <a href="#bao-gia" class="block whitespace-nowrap px-2 xl:px-2.5 py-2 text-[11.5px] xl:text-[12.5px] font-semibold rounded-md hover:bg-white/15 transition">
              Báo giá
            </a>
          </li>
          <li class="shrink-0">
            <a href="#tin-tuc" class="block whitespace-nowrap px-2 xl:px-2.5 py-2 text-[11.5px] xl:text-[12.5px] font-semibold rounded-md hover:bg-white/15 transition">
              Tin tức
            </a>
          </li>
          <li class="shrink-0">
            <a href="#lien-he" class="block whitespace-nowrap px-2 xl:px-2.5 py-2 text-[11.5px] xl:text-[12.5px] font-semibold rounded-md hover:bg-white/15 transition">
              Liên hệ
            </a>
          </li>
        </ul>
      </div>
    </nav>

    <!-- Thanh danh mục trượt ngang nhanh trên điện thoại -->
    <div class="lg:hidden w-full border-t border-slate-200" style="background-color: var(--brand-primary);">
      <div class="flex items-center gap-1.5 overflow-x-auto no-scrollbar px-3 py-2 text-white">
        <a href="#trang-chu" class="whitespace-nowrap px-2.5 py-1 text-[11.5px] font-semibold rounded-md bg-white/15">Trang chủ</a>
        <a href="#cat-cua-cong" class="whitespace-nowrap px-2.5 py-1 text-[11.5px] font-medium rounded-md hover:bg-white/15">Cửa &amp; Cổng</a>
        <a href="#cat-mai-che" class="whitespace-nowrap px-2.5 py-1 text-[11.5px] font-medium rounded-md hover:bg-white/15">Mái Che &amp; Nhà Xưởng</a>
        <a href="#cat-cau-thang" class="whitespace-nowrap px-2.5 py-1 text-[11.5px] font-medium rounded-md hover:bg-white/15">Cầu Thang &amp; Lan Can</a>
        <a href="#cat-hang-rao" class="whitespace-nowrap px-2.5 py-1 text-[11.5px] font-medium rounded-md hover:bg-white/15">Hàng Rào &amp; Khung Bảo Vệ</a>
        <a href="#cat-theo-yeu-cau" class="whitespace-nowrap px-2.5 py-1 text-[11.5px] font-medium rounded-md hover:bg-white/15">Cơ Khí Theo Yêu Cầu</a>
        <a href="#cong-trinh" class="whitespace-nowrap px-2.5 py-1 text-[11.5px] font-medium rounded-md hover:bg-white/15">Công trình</a>
        <a href="#bao-gia" class="whitespace-nowrap px-2.5 py-1 text-[11.5px] font-medium rounded-md hover:bg-white/15">Báo giá</a>
        <a href="#tin-tuc" class="whitespace-nowrap px-2.5 py-1 text-[11.5px] font-medium rounded-md hover:bg-white/15">Tin tức</a>
        <a href="#lien-he" class="whitespace-nowrap px-2.5 py-1 text-[11.5px] font-medium rounded-md hover:bg-white/15">Liên hệ</a>
      </div>
    </div>
  </header>

  <!-- ============================================================
       MENU DRAWER TRÊN ĐIỆN THOẠI (Đầy đủ danh mục & danh mục con)
  ============================================================ -->
  <div id="mobileMenuOverlay" class="fixed inset-0 bg-black/50 z-50 hidden transition-opacity">
    <aside class="w-[84%] max-w-[330px] h-full bg-white shadow-2xl flex flex-col overflow-hidden">
      <div class="flex items-center justify-between px-4 py-3.5 text-white" style="background-color: var(--brand-primary);">
        <div class="flex items-center gap-2.5">
          <img
            src="https://lh3.googleusercontent.com/d/1m9Y2UKnqo_qSO-9V9GCJE2WeVud4MhXR=w200"
            alt="Logo Cơ Khí DƯƠNG LỄ"
            onerror="handleDriveImgError(this, '1m9Y2UKnqo_qSO-9V9GCJE2WeVud4MhXR', 'DL')"
            class="h-8 w-auto bg-white rounded p-0.5 object-contain"
          />
          <span class="font-bold text-sm">CƠ KHÍ DƯƠNG LỄ</span>
        </div>
        <button id="mobileMenuCloseBtn" type="button" aria-label="Đóng menu" class="w-8 h-8 flex items-center justify-center rounded-lg hover:bg-white/15">
          <i class="fa-solid fa-xmark text-lg"></i>
        </button>
      </div>

      <div class="flex-1 overflow-y-auto divide-y divide-slate-100 text-sm">
        <a href="#trang-chu" onclick="closeMobileMenu()" class="block px-4 py-3 font-semibold text-slate-800 hover:bg-slate-50">Trang chủ</a>
        <a href="#gioi-thieu" onclick="closeMobileMenu()" class="block px-4 py-3 font-semibold text-slate-800 hover:bg-slate-50">Giới thiệu</a>

        <!-- Accordion 1 -->
        <div>
          <button type="button" onclick="toggleMobileSub(this)" class="w-full flex items-center justify-between px-4 py-3 font-semibold text-slate-800 hover:bg-slate-50">
            <span>Cửa &amp; Cổng Cơ Khí</span>
            <i class="fa-solid fa-chevron-down text-xs text-slate-400 transition-transform"></i>
          </button>
          <div class="hidden bg-slate-50 pl-6 pr-4 py-1.5 space-y-2 text-xs text-slate-600">
            <a href="#cat-cua-cong" onclick="closeMobileMenu()" class="block py-1.5">• Cửa cổng sắt nghệ thuật</a>
            <a href="#cat-cua-cong" onclick="closeMobileMenu()" class="block py-1.5">• Cửa đi sắt hộp, cửa kính khung thép</a>
            <a href="#cat-cua-cong" onclick="closeMobileMenu()" class="block py-1.5">• Cửa cuốn, cửa kéo</a>
          </div>
        </div>

        <!-- Accordion 2 -->
        <div>
          <button type="button" onclick="toggleMobileSub(this)" class="w-full flex items-center justify-between px-4 py-3 font-semibold text-slate-800 hover:bg-slate-50">
            <span>Mái Che &amp; Khung Nhà Xưởng</span>
            <i class="fa-solid fa-chevron-down text-xs text-slate-400 transition-transform"></i>
          </button>
          <div class="hidden bg-slate-50 pl-6 pr-4 py-1.5 space-y-2 text-xs text-slate-600">
            <a href="#cat-mai-che" onclick="closeMobileMenu()" class="block py-1.5">• Mái hiên, mái vòm, mái bạt kéo</a>
            <a href="#cat-mai-che" onclick="closeMobileMenu()" class="block py-1.5">• Mái tôn chống nóng, mái kính lấy sáng khung sắt/thép</a>
            <a href="#cat-mai-che" onclick="closeMobileMenu()" class="block py-1.5">• Thi công nhà khung thép dân dụng, nhà tiền chế nhỏ</a>
          </div>
        </div>

        <!-- Accordion 3 -->
        <div>
          <button type="button" onclick="toggleMobileSub(this)" class="w-full flex items-center justify-between px-4 py-3 font-semibold text-slate-800 hover:bg-slate-50">
            <span>Cầu Thang &amp; Lan Can</span>
            <i class="fa-solid fa-chevron-down text-xs text-slate-400 transition-transform"></i>
          </button>
          <div class="hidden bg-slate-50 pl-6 pr-4 py-1.5 space-y-2 text-xs text-slate-600">
            <a href="#cat-cau-thang" onclick="closeMobileMenu()" class="block py-1.5">• Cầu thang sắt thoát hiểm, cầu thang xương cá</a>
            <a href="#cat-cau-thang" onclick="closeMobileMenu()" class="block py-1.5">• Lan can ban công sắt mỹ thuật, lan can kính tay vịn thép/inox</a>
          </div>
        </div>

        <!-- Accordion 4 -->
        <div>
          <button type="button" onclick="toggleMobileSub(this)" class="w-full flex items-center justify-between px-4 py-3 font-semibold text-slate-800 hover:bg-slate-50">
            <span>Hàng Rào &amp; Khung Bảo Vệ</span>
            <i class="fa-solid fa-chevron-down text-xs text-slate-400 transition-transform"></i>
          </button>
          <div class="hidden bg-slate-50 pl-6 pr-4 py-1.5 space-y-2 text-xs text-slate-600">
            <a href="#cat-hang-rao" onclick="closeMobileMenu()" class="block py-1.5">• Hàng rào sắt chống trộm, hàng rào nghệ thuật</a>
            <a href="#cat-hang-rao" onclick="closeMobileMenu()" class="block py-1.5">• Khung bảo vệ cửa sổ, chuồng cọp ban công</a>
          </div>
        </div>

        <!-- Accordion 5 -->
        <div>
          <button type="button" onclick="toggleMobileSub(this)" class="w-full flex items-center justify-between px-4 py-3 font-semibold text-slate-800 hover:bg-slate-50">
            <span>Cơ Khí Dân Dụng Theo Yêu Cầu</span>
            <i class="fa-solid fa-chevron-down text-xs text-slate-400 transition-transform"></i>
          </button>
          <div class="hidden bg-slate-50 pl-6 pr-4 py-1.5 space-y-2 text-xs text-slate-600">
            <a href="#cat-theo-yeu-cau" onclick="closeMobileMenu()" class="block py-1.5">• Gia công kệ sắt, bàn ghế khung sắt mặt gỗ, nội thất công nghiệp</a>
            <a href="#cat-theo-yeu-cau" onclick="closeMobileMenu()" class="block py-1.5">• Các hạng mục cơ khí đặc thù khác theo bản vẽ</a>
          </div>
        </div>

        <a href="#cong-trinh" onclick="closeMobileMenu()" class="block px-4 py-3 font-semibold text-slate-800 hover:bg-slate-50">Công trình</a>
        <a href="#bao-gia" onclick="closeMobileMenu()" class="block px-4 py-3 font-semibold text-slate-800 hover:bg-slate-50">Báo giá</a>
        <a href="#tin-tuc" onclick="closeMobileMenu()" class="block px-4 py-3 font-semibold text-slate-800 hover:bg-slate-50">Tin tức</a>
        <a href="#lien-he" onclick="closeMobileMenu()" class="block px-4 py-3 font-semibold text-slate-800 hover:bg-slate-50">Liên hệ</a>
      </div>

      <div class="p-4 border-t border-slate-200 bg-slate-50 text-xs text-slate-600 space-y-1">
        <div class="font-bold text-slate-800">Cơ Khí DƯƠNG LỄ - Đà Nẵng</div>
        <div>Hotline: <a href="tel:0765255557" class="font-bold text-amber-700">0765.255.557</a></div>
        <div>Website: cokhiduongle.com</div>
      </div>
    </aside>
  </div>

  <!-- ============================================================
       MAIN CONTENT
  ============================================================ -->
  <main id="trang-chu" class="w-full overflow-x-hidden">

    <!-- ============================================================
         HERO BANNER TỰ TRƯỢT (2 BANNER KÍCH THƯỚC BẰNG NHAU)
         - Hình ảnh và chữ nằm trọn trong banner
         - Chữ cách xa viền banner (padding rộng an toàn)
         - Không bị thiếu hay cắt chữ trên cả điện thoại và máy tính
    ============================================================ -->
    <section class="site-container pt-3 sm:pt-4 pb-4 sm:pb-6">
      <div
        id="heroSlider"
        class="relative w-full overflow-hidden rounded-2xl shadow-md border border-slate-200 select-none"
        style="background-color: var(--brand-dark);"
      >
        <div id="heroTrack" class="hero-track">

          <!-- BANNER 1: Chuyên Cửa Cổng Sắt, Cầu Thang, Lan Can & Hàng Rào -->
          <div class="hero-slide">
            <div class="w-full h-full min-h-[390px] sm:min-h-[370px] lg:min-h-[420px] flex items-center bg-gradient-to-br from-[#0D2440] via-[#14365D] to-[#1E4E84] px-8 py-8 sm:px-14 sm:py-10 lg:px-20 lg:py-12">
              <div class="w-full grid grid-cols-1 md:grid-cols-12 gap-5 sm:gap-8 items-center">
                <!-- Nội dung chữ cách xa viền ảnh banner -->
                <div class="md:col-span-7 text-white space-y-3 sm:space-y-4">
                  <p class="text-[11px] sm:text-xs font-semibold uppercase tracking-widest text-amber-300">
                    CƠ KHÍ DƯƠNG LỄ • THÀNH PHỐ ĐÀ NẴNG
                  </p>
                  <h1 class="text-xl sm:text-3xl lg:text-4xl font-extrabold leading-snug text-white">
                    Gia Công Cửa Cổng Sắt Nghệ Thuật &amp; Cơ Khí Dân Dụng Chuẩn Đẹp
                  </h1>
                  <p class="text-xs sm:text-sm lg:text-base text-slate-200 leading-relaxed max-w-xl">
                    Thiết kế &amp; thi công trọn gói cửa cổng sắt CNC, cửa đi sắt hộp, cầu thang xương cá, lan can và hàng rào bảo vệ tại Đà Nẵng. Bền chắc vượt thời gian, giá gốc tại xưởng.
                  </p>
                  <div class="flex flex-wrap items-center gap-2.5 sm:gap-3 pt-1">
                    <a
                      href="#form-bao-gia"
                      class="inline-flex items-center gap-2 px-4 sm:px-5 py-2.5 rounded-lg text-xs sm:text-sm font-bold text-white shadow transition"
                      style="background-color: var(--brand-accent);"
                    >
                      <i class="fa-solid fa-file-invoice-dollar"></i>
                      <span>Nhận Báo Giá Ngay</span>
                    </a>
                    <a
                      href="tel:0765255557"
                      class="inline-flex items-center gap-2 px-4 sm:px-5 py-2.5 rounded-lg text-xs sm:text-sm font-semibold text-white border border-white/40 hover:bg-white/10 transition"
                    >
                      <i class="fa-solid fa-phone"></i>
                      <span>0765.255.557</span>
                    </a>
                  </div>
                </div>

                <!-- Ảnh nằm trọn trong khung banner -->
                <div class="md:col-span-5 flex justify-center">
                  <div class="w-full max-w-[380px] aspect-[16/10] rounded-xl overflow-hidden border-2 border-white/25 shadow-lg bg-slate-900">
                    <img
                      src="https://lh3.googleusercontent.com/d/1yQLMmEfLmMn1oeWYh097cYkVDc7hXmwz=w1000"
                      alt="Cửa cổng sắt nghệ thuật Cơ Khí Dương Lễ Đà Nẵng"
                      onerror="handleDriveImgError(this, '1yQLMmEfLmMn1oeWYh097cYkVDc7hXmwz', 'Cua+Cong+Sat+Nghe+Thuat')"
                      class="w-full h-full object-cover"
                    />
                  </div>
                </div>
              </div>
            </div>
          </div>

          <!-- BANNER 2: Mái Che, Mái Tôn Chống Nóng & Nhà Thép Tiền Chế Đà Nẵng (CÙNG KÍCH THƯỚC BANNER 1) -->
          <div class="hero-slide">
            <div class="w-full h-full min-h-[390px] sm:min-h-[370px] lg:min-h-[420px] flex items-center bg-gradient-to-br from-[#102A43] via-[#1B3B64] to-[#0D2440] px-8 py-8 sm:px-14 sm:py-10 lg:px-20 lg:py-12">
              <div class="w-full grid grid-cols-1 md:grid-cols-12 gap-5 sm:gap-8 items-center">
                <!-- Nội dung chữ cách xa viền ảnh banner -->
                <div class="md:col-span-7 text-white space-y-3 sm:space-y-4">
                  <p class="text-[11px] sm:text-xs font-semibold uppercase tracking-widest text-amber-300">
                    THI CÔNG TRỌN GÓI • BẢO HÀNH DÀI HẠN
                  </p>
                  <h2 class="text-xl sm:text-3xl lg:text-4xl font-extrabold leading-snug text-white">
                    Thi Công Mái Che, Mái Tôn &amp; Nhà Thép Tiền Chế Tại Đà Nẵng
                  </h2>
                  <p class="text-xs sm:text-sm lg:text-base text-slate-200 leading-relaxed max-w-xl">
                    Chuyên nhà thép tiền chế quán cafe, nhà hàng, mái hiên nhà phố, mái tôn chống nóng, đóng tôn chống thấm và gia công cơ khí theo bản vẽ kiến trúc sư.
                  </p>
                  <div class="flex flex-wrap items-center gap-2.5 sm:gap-3 pt-1">
                    <a
                      href="#cong-trinh"
                      class="inline-flex items-center gap-2 px-4 sm:px-5 py-2.5 rounded-lg text-xs sm:text-sm font-bold text-white shadow transition"
                      style="background-color: var(--brand-accent);"
                    >
                      <i class="fa-solid fa-helmet-safety"></i>
                      <span>Xem Dự Án Đà Nẵng</span>
                    </a>
                    <a
                      href="#bao-gia"
                      class="inline-flex items-center gap-2 px-4 sm:px-5 py-2.5 rounded-lg text-xs sm:text-sm font-semibold text-white border border-white/40 hover:bg-white/10 transition"
                    >
                      <i class="fa-solid fa-list-check"></i>
                      <span>Bảng Báo Giá 2026</span>
                    </a>
                  </div>
                </div>

                <!-- Ảnh nằm trọn trong khung banner -->
                <div class="md:col-span-5 flex justify-center">
                  <div class="w-full max-w-[380px] aspect-[16/10] rounded-xl overflow-hidden border-2 border-white/25 shadow-lg bg-slate-900">
                    <img
                      src="https://lh3.googleusercontent.com/d/1bWMUAfw8sdcM8yeQpxa6OivI0eBCO8HX=w1000"
                      alt="Thi công nhà thép tiền chế quán cafe nhà hàng tại Đà Nẵng"
                      onerror="handleDriveImgError(this, '1bWMUAfw8sdcM8yeQpxa6OivI0eBCO8HX', 'Nha+Thep+Tien+Che')"
                      class="w-full h-full object-cover"
                    />
                  </div>
                </div>
              </div>
            </div>
          </div>

        </div>

        <!-- Nút điều hướng Trái/Phải gọn ở mép, không đè chữ -->
        <button
          id="heroPrevBtn"
          type="button"
          aria-label="Banner trước"
          class="absolute left-2 sm:left-3 top-1/2 -translate-y-1/2 w-8 h-8 sm:w-9 sm:h-9 rounded-full bg-black/35 hover:bg-black/60 text-white flex items-center justify-center transition z-10"
        >
          <i class="fa-solid fa-chevron-left text-xs sm:text-sm"></i>
        </button>
        <button
          id="heroNextBtn"
          type="button"
          aria-label="Banner tiếp theo"
          class="absolute right-2 sm:right-3 top-1/2 -translate-y-1/2 w-8 h-8 sm:w-9 sm:h-9 rounded-full bg-black/35 hover:bg-black/60 text-white flex items-center justify-center transition z-10"
        >
          <i class="fa-solid fa-chevron-right text-xs sm:text-sm"></i>
        </button>

        <!-- Dấu chấm chỉ báo 2 slide -->
        <div class="absolute bottom-3 left-1/2 -translate-x-1/2 flex items-center gap-2 z-10">
          <button type="button" data-slide="0" aria-label="Slide 1" class="hero-dot w-6 h-2 rounded-full bg-amber-400 transition-all"></button>
          <button type="button" data-slide="1" aria-label="Slide 2" class="hero-dot w-2.5 h-2 rounded-full bg-white/50 hover:bg-white/80 transition-all"></button>
        </div>
      </div>
    </section>

    <!-- ============================================================
         GIỚI THIỆU NGẮN GỌN (PHONG CÁCH FLATSOME GIỐNG COKHILENGOC.COM)
    ============================================================ -->
    <section id="gioi-thieu" class="site-container py-6 sm:py-9">
      <div class="bg-slate-50 border border-slate-200 rounded-2xl p-5 sm:p-7 lg:p-8">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
          <div class="lg:col-span-7 space-y-3">
            <h2 class="text-lg sm:text-2xl font-extrabold uppercase tracking-tight" style="color: var(--brand-primary);">
              Về Cơ Khí DƯƠNG LỄ – Đà Nẵng
            </h2>
            <p class="text-sm text-slate-600 leading-relaxed">
              <strong>Cơ Khí DƯƠNG LỄ</strong> là xưởng gia công và thi công cơ khí dân dụng, kết cấu thép uy tín hàng đầu tại <strong>Thành phố Đà Nẵng</strong>. Chúng tôi chuyên thiết kế và lắp đặt trực tiếp: Cửa cổng sắt nghệ thuật, cửa đi sắt hộp, cửa cuốn – cửa kéo, mái hiên – mái tôn chống nóng, nhà khung thép tiền chế, cầu thang xương cá, lan can ban công, hàng rào chống trộm và nội thất khung sắt theo yêu cầu.
            </p>
            <p class="text-sm text-slate-600 leading-relaxed">
              Với đội ngũ thợ cơ khí lành nghề, quy trình hàn cắt tỉ mỉ cùng vật tư chính hãng Hòa Phát, Hoa Sen, Cơ Khí DƯƠNG LỄ cam kết mang đến công trình chắc chắn, thẩm mỹ cao, đúng tiến độ và chi phí tối ưu nhất cho mọi khách hàng.
            </p>
            <div class="grid grid-cols-2 sm:grid-cols-4 gap-3 pt-2">
              <div class="bg-white border border-slate-200 rounded-xl p-3 text-center">
                <i class="fa-solid fa-users-gear text-lg mb-1" style="color: var(--brand-accent);"></i>
                <div class="text-xs font-bold text-slate-800">Thợ Tay Nghề Cao</div>
              </div>
              <div class="bg-white border border-slate-200 rounded-xl p-3 text-center">
                <i class="fa-solid fa-shield-halved text-lg mb-1" style="color: var(--brand-accent);"></i>
                <div class="text-xs font-bold text-slate-800">Vật Tư Chính Hãng</div>
              </div>
              <div class="bg-white border border-slate-200 rounded-xl p-3 text-center">
                <i class="fa-solid fa-ruler-combined text-lg mb-1" style="color: var(--brand-accent);"></i>
                <div class="text-xs font-bold text-slate-800">Khảo Sát Tận Nơi</div>
              </div>
              <div class="bg-white border border-slate-200 rounded-xl p-3 text-center">
                <i class="fa-solid fa-hand-holding-dollar text-lg mb-1" style="color: var(--brand-accent);"></i>
                <div class="text-xs font-bold text-slate-800">Giá Gốc Tại Xưởng</div>
              </div>
            </div>
          </div>

          <div class="lg:col-span-5">
            <div class="rounded-xl overflow-hidden border border-slate-200 shadow-sm aspect-[16/10] bg-white">
              <img
                src="https://lh3.googleusercontent.com/d/1vnHaHW4ajf3ypCTwAz5WpDGBfQGidnup=w1000"
                alt="Xưởng thi công Cơ Khí Dương Lễ Đà Nẵng"
                onerror="handleDriveImgError(this, '1vnHaHW4ajf3ypCTwAz5WpDGBfQGidnup', 'Co+Khi+Duong+Le')"
                class="w-full h-full object-cover"
              />
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ============================================================
         DANH MỤC SẢN PHẨM (RENDER TỰ ĐỘNG THEO 5 NHÓM CHÍNH)
         - Điện thoại: 2 cột sắc nét, tên sản phẩm hiển thị đầy đủ không cắt chữ
         - Máy tính: 4 cột thoáng đẹp chuẩn Flatsome
         - Giá bán, giá gốc & nhãn giảm giá % góc trên bên trái ảnh
    ============================================================ -->
    <div id="productSectionsContainer" class="space-y-8 sm:space-y-11 py-2"></div>

    <!-- ============================================================
         DỰ ÁN TIÊU BIỂU TẠI ĐÀ NẴNG (4 HẠNG MỤC THỰC TẾ)
    ============================================================ -->
    <section id="cong-trinh" class="w-full bg-slate-50 border-y border-slate-200 py-8 sm:py-12 mt-8">
      <div class="site-container">
        <div class="flex flex-wrap items-center justify-between gap-2 pb-3 mb-6 border-b-2 border-slate-200">
          <h2 class="text-base sm:text-xl font-extrabold uppercase tracking-tight" style="color: var(--brand-primary);">
            Dự Án Tiêu Biểu Đã Thi Công Tại Đà Nẵng
          </h2>
          <a href="#form-bao-gia" class="text-xs sm:text-sm font-semibold hover:underline" style="color: var(--brand-accent);">
            Đặt lịch khảo sát <i class="fa-solid fa-angle-right ml-0.5"></i>
          </a>
        </div>

        <div class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-5">
          <!-- Dự án 1 -->
          <article class="bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col">
            <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
              <img
                src="https://lh3.googleusercontent.com/d/1bWMUAfw8sdcM8yeQpxa6OivI0eBCO8HX=w900"
                alt="Nhà Thép Tiền Chế Cho Nhà Hàng, Quán Cafe tại Đà Nẵng"
                onerror="handleDriveImgError(this, '1bWMUAfw8sdcM8yeQpxa6OivI0eBCO8HX', 'Nha+Thep+Tien+Che')"
                class="w-full h-full object-cover hover:scale-105 transition duration-300"
              />
            </div>
            <div class="p-3 sm:p-4 flex-1 flex flex-col justify-between">
              <div>
                <h3 class="text-xs sm:text-sm font-bold text-slate-800 leading-snug break-words">
                  Nhà Thép Tiền Chế Cho Nhà Hàng, Quán Cafe
                </h3>
                <p class="mt-1.5 text-[11px] sm:text-xs text-slate-500 leading-relaxed">
                  Thi công kết cấu khung thép tiền chế không gian mở, độ bền cao và tối ưu thời gian hoàn thiện tại Đà Nẵng.
                </p>
              </div>
              <div class="mt-3 pt-2 border-t border-slate-100 text-[11px] font-medium text-slate-500">
                <i class="fa-solid fa-location-dot mr-1" style="color: var(--brand-accent);"></i>TP. Đà Nẵng
              </div>
            </div>
          </article>

          <!-- Dự án 2 -->
          <article class="bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col">
            <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
              <img
                src="https://lh3.googleusercontent.com/d/155nmh-RIM23KN49B03gHr4rgz9HUROuZ=w900"
                alt="Thi công mái hiên nhà phố tại Đà Nẵng"
                onerror="handleDriveImgError(this, '155nmh-RIM23KN49B03gHr4rgz9HUROuZ', 'Mai+Hien+Nha+Pho')"
                class="w-full h-full object-cover hover:scale-105 transition duration-300"
              />
            </div>
            <div class="p-3 sm:p-4 flex-1 flex flex-col justify-between">
              <div>
                <h3 class="text-xs sm:text-sm font-bold text-slate-800 leading-snug break-words">
                  Thi Công Mái Hiên Nhà Phố Tại Đà Nẵng
                </h3>
                <p class="mt-1.5 text-[11px] sm:text-xs text-slate-500 leading-relaxed">
                  Lắp đặt khung thép hộp sơn chống gỉ kết hợp mái che thẩm mỹ, che nắng mưa hiệu quả cho mặt tiền nhà phố.
                </p>
              </div>
              <div class="mt-3 pt-2 border-t border-slate-100 text-[11px] font-medium text-slate-500">
                <i class="fa-solid fa-location-dot mr-1" style="color: var(--brand-accent);"></i>TP. Đà Nẵng
              </div>
            </div>
          </article>

          <!-- Dự án 3 -->
          <article class="bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col">
            <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
              <img
                src="https://lh3.googleusercontent.com/d/1CHJ-ykyrYvZTBD0K5igXwrhGhmxxpFy0=w900"
                alt="Thi công đóng tôn chống thấm tại Đà Nẵng"
                onerror="handleDriveImgError(this, '1CHJ-ykyrYvZTBD0K5igXwrhGhmxxpFy0', 'Dong+Ton+Chong+Tham')"
                class="w-full h-full object-cover hover:scale-105 transition duration-300"
              />
            </div>
            <div class="p-3 sm:p-4 flex-1 flex flex-col justify-between">
              <div>
                <h3 class="text-xs sm:text-sm font-bold text-slate-800 leading-snug break-words">
                  Thi Công Đóng Tôn Chống Thấm Tường Đà Nẵng
                </h3>
                <p class="mt-1.5 text-[11px] sm:text-xs text-slate-500 leading-relaxed">
                  Giải pháp đóng tôn chống thấm mặt hông nhà chuyên nghiệp, chịu gió bão miền Trung, bảo vệ tường bền lâu.
                </p>
              </div>
              <div class="mt-3 pt-2 border-t border-slate-100 text-[11px] font-medium text-slate-500">
                <i class="fa-solid fa-location-dot mr-1" style="color: var(--brand-accent);"></i>TP. Đà Nẵng
              </div>
            </div>
          </article>

          <!-- Dự án 4 -->
          <article class="bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col">
            <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
              <img
                src="https://lh3.googleusercontent.com/d/1h5w6T6OysOgf0zCzjgbGemX5mAMXGqEW=w900"
                alt="Thi công cầu thang sắt tại Đà Nẵng"
                onerror="handleDriveImgError(this, '1h5w6T6OysOgf0zCzjgbGemX5mAMXGqEW', 'Cau+Thang+Sat')"
                class="w-full h-full object-cover hover:scale-105 transition duration-300"
              />
            </div>
            <div class="p-3 sm:p-4 flex-1 flex flex-col justify-between">
              <div>
                <h3 class="text-xs sm:text-sm font-bold text-slate-800 leading-snug break-words">
                  Thi Công Cầu Thang Sắt Nhà Phố &amp; Công Trình
                </h3>
                <p class="mt-1.5 text-[11px] sm:text-xs text-slate-500 leading-relaxed">
                  Gia công cầu thang sắt khung hộp chắc chắn, mối hàn mịn đẹp, sơn tĩnh điện chống trầy xước an toàn khi sử dụng.
                </p>
              </div>
              <div class="mt-3 pt-2 border-t border-slate-100 text-[11px] font-medium text-slate-500">
                <i class="fa-solid fa-location-dot mr-1" style="color: var(--brand-accent);"></i>TP. Đà Nẵng
              </div>
            </div>
          </article>
        </div>
      </div>
    </section>

    <!-- ============================================================
         BẢNG BÁO GIÁ & FORM YÊU CẦU BÁO GIÁ TRANG CHỦ
    ============================================================ -->
    <section id="bao-gia" class="site-container py-8 sm:py-12">
      <div class="flex flex-wrap items-center justify-between gap-2 pb-3 mb-6 border-b-2 border-slate-200">
        <h2 class="text-base sm:text-xl font-extrabold uppercase tracking-tight" style="color: var(--brand-primary);">
          Bảng Báo Giá Tham Khảo &amp; Yêu Cầu Tư Vấn Miễn Phí
        </h2>
        <span class="text-xs text-slate-500">Cập nhật 2026 tại TP. Đà Nẵng</span>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">
        <!-- Bảng Báo Giá Tham Khảo -->
        <div class="lg:col-span-7 bg-white border border-slate-200 rounded-2xl overflow-hidden shadow-sm">
          <div class="px-4 py-3 text-white font-bold text-sm" style="background-color: var(--brand-primary);">
            Bảng Giá Gia Công &amp; Thi Công Cơ Khí DƯƠNG LỄ
          </div>
          <div class="overflow-x-auto">
            <table class="w-full text-left border-collapse text-xs sm:text-sm">
              <thead>
                <tr class="bg-slate-50 text-slate-700 border-b border-slate-200">
                  <th class="py-3 px-3 sm:px-4 font-bold">Hạng Mục Thi Công</th>
                  <th class="py-3 px-3 sm:px-4 font-bold">Quy Cách Cơ Bản</th>
                  <th class="py-3 px-3 sm:px-4 font-bold text-right">Đơn Giá</th>
                </tr>
              </thead>
              <tbody class="divide-y divide-slate-100 text-slate-700">
                <tr class="hover:bg-slate-50">
                  <td class="py-3 px-3 sm:px-4 font-semibold">Cửa cổng sắt nghệ thuật / CNC</td>
                  <td class="py-3 px-3 sm:px-4 text-slate-500">Thép tấm CNC / sắt mỹ thuật, sơn 2 thành phần</td>
                  <td class="py-3 px-3 sm:px-4 text-right font-bold text-red-600 whitespace-nowrap">Từ 1.550.000đ/m²</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-3 px-3 sm:px-4 font-semibold">Cửa đi sắt hộp, cửa kính khung thép</td>
                  <td class="py-3 px-3 sm:px-4 text-slate-500">Sắt hộp Hòa Phát 40x80 dày 1.4ly</td>
                  <td class="py-3 px-3 sm:px-4 text-right font-bold text-red-600 whitespace-nowrap">Từ 1.150.000đ/m²</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-3 px-3 sm:px-4 font-semibold">Cửa cuốn, cửa kéo Đài Loan</td>
                  <td class="py-3 px-3 sm:px-4 text-slate-500">Nan nhôm khe thoáng / lá tôn mạ màu</td>
                  <td class="py-3 px-3 sm:px-4 text-right font-bold text-red-600 whitespace-nowrap">Từ 780.000đ/m²</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-3 px-3 sm:px-4 font-semibold">Mái hiên, mái tôn chống nóng</td>
                  <td class="py-3 px-3 sm:px-4 text-slate-500">Khung xà gồ kẽm + tôn PU chống nóng</td>
                  <td class="py-3 px-3 sm:px-4 text-right font-bold text-red-600 whitespace-nowrap">Từ 320.000đ/m²</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-3 px-3 sm:px-4 font-semibold">Nhà khung thép tiền chế dân dụng</td>
                  <td class="py-3 px-3 sm:px-4 text-slate-500">Thép hình I, H, xà gồ C hoàn thiện</td>
                  <td class="py-3 px-3 sm:px-4 text-right font-bold text-red-600 whitespace-nowrap">Từ 1.650.000đ/m²</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-3 px-3 sm:px-4 font-semibold">Cầu thang sắt xương cá &amp; lan can</td>
                  <td class="py-3 px-3 sm:px-4 text-slate-500">Khung thép dày, tay vịn sắt/inox/gỗ</td>
                  <td class="py-3 px-3 sm:px-4 text-right font-bold text-red-600 whitespace-nowrap">Từ 890.000đ/md</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-3 px-3 sm:px-4 font-semibold">Hàng rào &amp; khung bảo vệ cửa sổ</td>
                  <td class="py-3 px-3 sm:px-4 text-slate-500">Sắt hộp mạ kẽm sơn hoàn thiện</td>
                  <td class="py-3 px-3 sm:px-4 text-right font-bold text-red-600 whitespace-nowrap">Từ 580.000đ/m²</td>
                </tr>
              </tbody>
            </table>
          </div>
          <div class="px-4 py-3 bg-slate-50 border-t border-slate-200 text-xs text-slate-500">
            * Đơn giá mang tính tham khảo và đã bao gồm công lắp đặt tại TP. Đà Nẵng. Gửi yêu cầu để nhận báo giá chính xác theo khối lượng thực tế.
          </div>
        </div>

        <!-- Form Yêu Cầu & Báo Giá Trang Chủ -->
        <div id="form-bao-gia" class="lg:col-span-5 bg-white border border-slate-200 rounded-2xl p-5 sm:p-6 shadow-sm">
          <h3 class="text-base sm:text-lg font-extrabold mb-1" style="color: var(--brand-primary);">
            Đăng Ký Tư Vấn &amp; Nhận Báo Giá Nhanh
          </h3>
          <p class="text-xs sm:text-sm text-slate-500 mb-4">
            Để lại thông tin, kỹ thuật viên Cơ Khí DƯƠNG LỄ sẽ liên hệ khảo sát và báo giá chi tiết trong 15 phút.
          </p>

          <form id="quoteForm" class="space-y-3.5">
            <div>
              <label for="qName" class="block text-xs font-semibold text-slate-700 mb-1">Họ và tên *</label>
              <input
                id="qName"
                type="text"
                required
                placeholder="Nhập họ tên của bạn"
                class="w-full h-10 px-3.5 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-slate-500"
              />
            </div>

            <div>
              <label for="qPhone" class="block text-xs font-semibold text-slate-700 mb-1">Số điện thoại / Zalo *</label>
              <input
                id="qPhone"
                type="tel"
                required
                placeholder="VD: 0765.255.557"
                class="w-full h-10 px-3.5 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-slate-500"
              />
            </div>

            <div>
              <label for="qCategory" class="block text-xs font-semibold text-slate-700 mb-1">Hạng mục cần thi công</label>
              <select
                id="qCategory"
                class="w-full h-10 px-3 text-sm border border-slate-300 rounded-lg bg-white focus:outline-none focus:border-slate-500"
              >
                <option value="Cửa & Cổng Cơ Khí">Cửa &amp; Cổng Cơ Khí</option>
                <option value="Mái Che & Khung Nhà Xưởng">Mái Che &amp; Khung Nhà Xưởng</option>
                <option value="Cầu Thang & Lan Can">Cầu Thang &amp; Lan Can</option>
                <option value="Hàng Rào & Khung Bảo Vệ">Hàng Rào &amp; Khung Bảo Vệ</option>
                <option value="Cơ Khí Dân Dụng Theo Yêu Cầu">Cơ Khí Dân Dụng Theo Yêu Cầu</option>
                <option value="Đóng Tôn Chống Thấm / Nhà Tiền Chế">Đóng Tôn Chống Thấm / Nhà Tiền Chế</option>
              </select>
            </div>

            <div>
              <label for="qNote" class="block text-xs font-semibold text-slate-700 mb-1">Kích thước / Mô tả yêu cầu</label>
              <textarea
                id="qNote"
                rows="3"
                placeholder="Nhập địa chỉ công trình tại Đà Nẵng, diện tích dự kiến hoặc mẫu bạn quan tâm..."
                class="w-full p-3 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-slate-500"
              ></textarea>
            </div>

            <button
              type="submit"
              class="w-full h-11 rounded-lg text-white font-bold text-sm shadow hover:opacity-95 transition flex items-center justify-center gap-2"
              style="background-color: var(--brand-accent);"
            >
              <i class="fa-solid fa-paper-plane"></i>
              <span>Gửi Yêu Cầu Báo Giá</span>
            </button>
          </form>
        </div>
      </div>
    </section>

    <!-- ============================================================
         DANH MỤC CÁC BÀI VIẾT & TIN TỨC TRANG CHỦ
         (Sử dụng đủ 3 ảnh bài viết công trình khách cung cấp)
    ============================================================ -->
    <section id="tin-tuc" class="w-full bg-slate-50 border-y border-slate-200 py-8 sm:py-12">
      <div class="site-container">
        <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-3 pb-3 mb-6 border-b-2 border-slate-200">
          <h2 class="text-base sm:text-xl font-extrabold uppercase tracking-tight" style="color: var(--brand-primary);">
            Tin Tức &amp; Bài Viết Công Trình
          </h2>

          <!-- Danh mục lọc bài viết ngay trang chủ -->
          <div class="flex flex-wrap items-center gap-1.5" id="articleFilterTabs">
            <button type="button" data-filter="all" class="article-tab px-3 py-1.5 rounded-lg text-xs font-semibold text-white transition" style="background-color: var(--brand-primary);">
              Tất cả bài viết
            </button>
            <button type="button" data-filter="cong-trinh" class="article-tab px-3 py-1.5 rounded-lg text-xs font-semibold bg-white border border-slate-200 text-slate-700 hover:bg-slate-100 transition">
              Công trình thực tế
            </button>
            <button type="button" data-filter="tu-van" class="article-tab px-3 py-1.5 rounded-lg text-xs font-semibold bg-white border border-slate-200 text-slate-700 hover:bg-slate-100 transition">
              Tư vấn kỹ thuật
            </button>
            <button type="button" data-filter="bao-gia" class="article-tab px-3 py-1.5 rounded-lg text-xs font-semibold bg-white border border-slate-200 text-slate-700 hover:bg-slate-100 transition">
              Kinh nghiệm &amp; Báo giá
            </button>
          </div>
        </div>

        <div id="articlesGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-5"></div>
      </div>
    </section>

    <!-- ============================================================
         LIÊN HỆ: BẢN ĐỒ GOOGLE MAP & FANPAGE FACEBOOK NGOÀI TRANG CHỦ
    ============================================================ -->
    <section id="lien-he" class="site-container py-8 sm:py-12">
      <div class="flex flex-wrap items-center justify-between gap-2 pb-3 mb-6 border-b-2 border-slate-200">
        <h2 class="text-base sm:text-xl font-extrabold uppercase tracking-tight" style="color: var(--brand-primary);">
          Bản Đồ Xưởng Tại Đà Nẵng &amp; Fanpage Cơ Khí DƯƠNG LỄ
        </h2>
        <span class="text-xs sm:text-sm font-semibold text-slate-600">
          Hotline: <a href="tel:0765255557" class="text-amber-700 hover:underline">0765.255.557</a>
        </span>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-stretch">
        <!-- Google Map Đà Nẵng hiển thị trực tiếp ngoài trang chủ -->
        <div class="lg:col-span-7 bg-white border border-slate-200 rounded-2xl overflow-hidden shadow-sm flex flex-col">
          <div class="px-4 py-3 bg-slate-50 border-b border-slate-200 flex items-center justify-between">
            <div class="flex items-center gap-2 text-sm font-bold text-slate-800">
              <i class="fa-solid fa-map-location-dot" style="color: var(--brand-accent);"></i>
              <span>Bản Đồ Google Map – Thành phố Đà Nẵng</span>
            </div>
            <a
              href="https://www.google.com/maps/search/?api=1&query=Th%C3%A0nh+ph%E1%BB%91+%C4%90%C3%A0+N%E1%BA%B5ng"
              target="_blank"
              rel="noopener noreferrer"
              class="text-xs font-semibold hover:underline"
              style="color: var(--brand-primary);"
            >
              Mở Google Maps <i class="fa-solid fa-arrow-up-right-from-square ml-0.5"></i>
            </a>
          </div>
          <div class="w-full h-[300px] sm:h-[360px] flex-1 bg-slate-100">
            <iframe
              title="Bản đồ Cơ Khí Dương Lễ - Thành phố Đà Nẵng"
              src="https://maps.google.com/maps?q=Th%C3%A0nh%20ph%E1%BB%91%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=13&ie=UTF8&iwloc=&output=embed"
              width="100%"
              height="100%"
              style="border:0; display:block;"
              allowfullscreen=""
              loading="lazy"
              referrerpolicy="no-referrer-when-downgrade"
            ></iframe>
          </div>
        </div>

        <!-- Fanpage Facebook Cơ Khí DƯƠNG LỄ trực tiếp ngoài trang chủ -->
        <div class="lg:col-span-5 bg-white border border-slate-200 rounded-2xl overflow-hidden shadow-sm flex flex-col">
          <div class="px-4 py-3 bg-slate-50 border-b border-slate-200 flex items-center justify-between">
            <div class="flex items-center gap-2 text-sm font-bold text-slate-800">
              <i class="fa-brands fa-facebook text-blue-600 text-base"></i>
              <span>Fanpage Cơ Khí DƯƠNG LỄ</span>
            </div>
            <a
              href="https://www.facebook.com/QuocDuong205"
              target="_blank"
              rel="noopener noreferrer"
              class="text-xs font-semibold text-blue-600 hover:underline"
            >
              Theo dõi trang <i class="fa-solid fa-arrow-up-right-from-square ml-0.5"></i>
            </a>
          </div>

          <div class="p-4 flex-1 flex flex-col justify-between gap-4">
            <!-- Nhúng Facebook Page Plugin chuẩn Flatsome -->
            <div class="w-full overflow-hidden rounded-xl border border-slate-200 bg-slate-50">
              <iframe
                title="Fanpage Cơ Khí Dương Lễ Facebook"
                src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2FQuocDuong205&tabs=timeline&width=500&height=250&small_header=false&adapt_container_width=true&hide_cover=false&show_facepile=true"
                width="100%"
                height="250"
                style="border:none; overflow:hidden; display:block;"
                scrolling="no"
                frameborder="0"
                allowfullscreen="true"
                allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share"
              ></iframe>
            </div>

            <!-- Thẻ kết nối nhanh Fanpage (hiển thị đẹp kể cả khi trình duyệt chặn plugin FB) -->
            <div class="flex items-center justify-between gap-3 p-3 rounded-xl bg-slate-50 border border-slate-200">
              <div class="flex items-center gap-3 min-w-0">
                <img
                  src="https://lh3.googleusercontent.com/d/1m9Y2UKnqo_qSO-9V9GCJE2WeVud4MhXR=w200"
                  alt="Logo Cơ Khí DƯƠNG LỄ"
                  onerror="handleDriveImgError(this, '1m9Y2UKnqo_qSO-9V9GCJE2WeVud4MhXR', 'DL')"
                  class="w-11 h-11 rounded-lg border border-slate-200 bg-white p-1 object-contain shrink-0"
                />
                <div class="min-w-0">
                  <div class="text-sm font-bold text-slate-800 truncate">Cơ Khí DƯƠNG LỄ</div>
                  <div class="text-xs text-slate-500 truncate">facebook.com/QuocDuong205</div>
                </div>
              </div>
              <a
                href="https://www.facebook.com/QuocDuong205"
                target="_blank"
                rel="noopener noreferrer"
                class="shrink-0 inline-flex items-center gap-1.5 px-3.5 py-2 rounded-lg bg-blue-600 hover:bg-blue-700 text-white text-xs font-bold transition"
              >
                <i class="fa-brands fa-facebook-f"></i>
                <span>Xem Fanpage</span>
              </a>
            </div>
          </div>
        </div>
      </div>
    </section>

  </main>

  <!-- ============================================================
       FOOTER CHUẨN FLATSOME
  ============================================================ -->
  <footer class="w-full text-slate-200 mt-4" style="background-color: var(--brand-dark);">
    <div class="site-container py-10">
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-8">
        <!-- Cột 1: Thông tin thương hiệu -->
        <div class="space-y-3">
          <div class="flex items-center gap-2.5">
            <img
              src="https://lh3.googleusercontent.com/d/1m9Y2UKnqo_qSO-9V9GCJE2WeVud4MhXR=w300"
              alt="Logo Cơ Khí DƯƠNG LỄ"
              onerror="handleDriveImgError(this, '1m9Y2UKnqo_qSO-9V9GCJE2WeVud4MhXR', 'DUONG+LE')"
              class="h-10 w-auto bg-white rounded-md p-1 object-contain"
            />
            <div>
              <div class="text-base font-extrabold text-white">CƠ KHÍ DƯƠNG LỄ</div>
              <div class="text-xs text-amber-300">cokhiduongle.com</div>
            </div>
          </div>
          <p class="text-xs sm:text-sm text-slate-300 leading-relaxed">
            Chuyên gia công và thi công cơ khí dân dụng, cửa cổng sắt nghệ thuật, mái che, nhà thép tiền chế, cầu thang, lan can và hàng rào chuyên nghiệp tại TP. Đà Nẵng.
          </p>
        </div>

        <!-- Cột 2: Thông tin liên hệ -->
        <div class="space-y-2.5">
          <h3 class="text-sm font-bold text-white uppercase tracking-wide pb-1.5 border-b border-white/15">
            Thông Tin Liên Hệ
          </h3>
          <ul class="space-y-2 text-xs sm:text-sm text-slate-300">
            <li class="flex items-start gap-2.5">
              <i class="fa-solid fa-location-dot mt-1 text-amber-400"></i>
              <span>Địa chỉ: Thành phố Đà Nẵng</span>
            </li>
            <li class="flex items-center gap-2.5">
              <i class="fa-solid fa-phone text-amber-400"></i>
              <a href="tel:0765255557" class="hover:text-white font-semibold">Hotline / Zalo: 0765.255.557</a>
            </li>
            <li class="flex items-center gap-2.5">
              <i class="fa-solid fa-globe text-amber-400"></i>
              <span>Website: cokhiduongle.com</span>
            </li>
            <li class="flex items-center gap-2.5">
              <i class="fa-brands fa-facebook text-amber-400"></i>
              <a href="https://www.facebook.com/QuocDuong205" target="_blank" rel="noopener noreferrer" class="hover:text-white">
                Fanpage Cơ Khí DƯƠNG LỄ
              </a>
            </li>
          </ul>
        </div>

        <!-- Cột 3: Danh mục sản phẩm -->
        <div class="space-y-2.5">
          <h3 class="text-sm font-bold text-white uppercase tracking-wide pb-1.5 border-b border-white/15">
            Danh Mục Sản Phẩm
          </h3>
          <ul class="space-y-2 text-xs sm:text-sm text-slate-300">
            <li><a href="#cat-cua-cong" class="hover:text-amber-300 transition">Cửa &amp; Cổng Cơ Khí</a></li>
            <li><a href="#cat-mai-che" class="hover:text-amber-300 transition">Mái Che &amp; Khung Nhà Xưởng</a></li>
            <li><a href="#cat-cau-thang" class="hover:text-amber-300 transition">Cầu Thang &amp; Lan Can</a></li>
            <li><a href="#cat-hang-rao" class="hover:text-amber-300 transition">Hàng Rào &amp; Khung Bảo Vệ</a></li>
            <li><a href="#cat-theo-yeu-cau" class="hover:text-amber-300 transition">Cơ Khí Dân Dụng Theo Yêu Cầu</a></li>
          </ul>
        </div>

        <!-- Cột 4: Liên kết nhanh -->
        <div class="space-y-2.5">
          <h3 class="text-sm font-bold text-white uppercase tracking-wide pb-1.5 border-b border-white/15">
            Hỗ Trợ Khách Hàng
          </h3>
          <ul class="space-y-2 text-xs sm:text-sm text-slate-300">
            <li><a href="#gioi-thieu" class="hover:text-amber-300 transition">Giới thiệu Cơ Khí DƯƠNG LỄ</a></li>
            <li><a href="#cong-trinh" class="hover:text-amber-300 transition">Công trình thực tế Đà Nẵng</a></li>
            <li><a href="#bao-gia" class="hover:text-amber-300 transition">Bảng báo giá thi công 2026</a></li>
            <li><a href="#tin-tuc" class="hover:text-amber-300 transition">Tin tức &amp; Tư vấn kỹ thuật</a></li>
            <li><a href="#form-bao-gia" class="hover:text-amber-300 transition">Yêu cầu khảo sát miễn phí</a></li>
          </ul>
        </div>
      </div>
    </div>

    <div class="border-t border-white/10 py-4 text-center text-xs text-slate-400">
      <div class="site-container">
        Bản quyền &copy; 2026 <strong>Cơ Khí DƯƠNG LỄ</strong> (cokhiduongle.com) – Thành phố Đà Nẵng. Hotline: 0765.255.557.
      </div>
    </div>
  </footer>

  <!-- ============================================================
       CÁC NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE
       (Tương thích gọn đẹp trên cả máy tính và điện thoại)
  ============================================================ -->
  <div class="fixed bottom-4 right-3 sm:bottom-6 sm:right-5 z-40 flex flex-col items-end gap-2.5">
    <!-- Facebook -->
    <a
      href="https://www.facebook.com/QuocDuong205"
      target="_blank"
      rel="noopener noreferrer"
      aria-label="Fanpage Facebook Cơ Khí Dương Lễ"
      class="group flex items-center gap-2 bg-[#1877F2] hover:bg-[#145DBF] text-white rounded-full shadow-lg px-3 py-2.5 sm:px-3.5 transition"
    >
      <i class="fa-brands fa-facebook-f text-base w-5 text-center"></i>
      <span class="hidden sm:inline text-xs font-bold pr-1">Facebook</span>
    </a>

    <!-- Zalo -->
    <a
      href="https://zalo.me/0765255557"
      target="_blank"
      rel="noopener noreferrer"
      aria-label="Nhắn Zalo 0765.255.557"
      class="group flex items-center gap-2 bg-[#0068FF] hover:bg-[#0052CC] text-white rounded-full shadow-lg px-3 py-2.5 sm:px-3.5 transition"
    >
      <span class="font-extrabold text-[11px] leading-none border border-white/80 rounded px-1 py-0.5">Zalo</span>
      <span class="hidden sm:inline text-xs font-bold pr-1">Chat Zalo</span>
    </a>

    <!-- Hotline -->
    <a
      href="tel:0765255557"
      aria-label="Gọi Hotline 0765.255.557"
      class="hotline-pulse flex items-center gap-2 bg-[#DC2626] hover:bg-[#B91C1C] text-white rounded-full shadow-xl px-3.5 py-2.5 sm:px-4 transition"
    >
      <i class="fa-solid fa-phone-volume text-base"></i>
      <span class="text-xs font-extrabold tracking-wide">0765.255.557</span>
    </a>
  </div>

  <!-- ============================================================
       MODAL CHI TIẾT SẢN PHẨM / BÀI VIẾT
  ============================================================ -->
  <div id="detailModal" class="fixed inset-0 bg-black/60 z-50 hidden items-center justify-center p-3 sm:p-5">
    <div class="bg-white rounded-2xl max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl border border-slate-200">
      <div class="flex items-center justify-between px-4 sm:px-6 py-3.5 border-b border-slate-200 sticky top-0 bg-white z-10">
        <h3 id="modalTitle" class="text-sm sm:text-base font-extrabold text-slate-800 pr-4"></h3>
        <button id="modalCloseBtn" type="button" aria-label="Đóng" class="w-8 h-8 rounded-lg hover:bg-slate-100 flex items-center justify-center text-slate-600 shrink-0">
          <i class="fa-solid fa-xmark text-lg"></i>
        </button>
      </div>
      <div id="modalBody" class="p-4 sm:p-6"></div>
    </div>
  </div>

  <!-- ============================================================
       NGĂN KÉO GIỎ HÀNG / DỰ TOÁN
  ============================================================ -->
  <div id="cartDrawerOverlay" class="fixed inset-0 bg-black/55 z-50 hidden justify-end">
    <aside class="w-full max-w-md h-full bg-white shadow-2xl flex flex-col">
      <div class="flex items-center justify-between px-4 py-4 text-white" style="background-color: var(--brand-primary);">
        <div class="flex items-center gap-2 font-bold text-sm">
          <i class="fa-solid fa-cart-shopping"></i>
          <span>Giỏ Hàng / Dự Toán Cơ Khí</span>
        </div>
        <button id="cartCloseBtn" type="button" aria-label="Đóng giỏ hàng" class="w-8 h-8 rounded-lg hover:bg-white/15 flex items-center justify-center">
          <i class="fa-solid fa-xmark text-lg"></i>
        </button>
      </div>

      <div id="cartItemsContainer" class="flex-1 overflow-y-auto p-4 space-y-3"></div>

      <div class="p-4 border-t border-slate-200 bg-slate-50 space-y-3">
        <div class="flex items-center justify-between text-sm">
          <span class="font-semibold text-slate-600">Tạm tính dự toán:</span>
          <span id="cartTotalText" class="text-base font-extrabold text-red-600">0đ</span>
        </div>
        <button
          id="cartCheckoutBtn"
          type="button"
          class="w-full h-11 rounded-lg text-white font-bold text-sm transition flex items-center justify-center gap-2"
          style="background-color: var(--brand-accent);"
        >
          <i class="fa-solid fa-file-signature"></i>
          <span>Gửi Yêu Cầu Báo Giá Giỏ Hàng</span>
        </button>
      </div>
    </aside>
  </div>

  <!-- ============================================================
       THÔNG BÁO TOAST (KHÔNG DÙNG ALERT)
  ============================================================ -->
  <div
    id="toastMessage"
    class="fixed top-20 left-1/2 -translate-x-1/2 z-[60] hidden items-center gap-2.5 px-4 py-3 rounded-xl bg-slate-900 text-white text-xs sm:text-sm font-medium shadow-2xl max-w-[92vw]"
  >
    <i class="fa-solid fa-circle-check text-emerald-400"></i>
    <span id="toastText"></span>
  </div>

  <!-- ============================================================
       JAVASCRIPT: DỮ LIỆU SẢN PHẨM, BÀI VIẾT, SLIDER, GIỎ HÀNG & TÌM KIẾM
  ============================================================ -->
  <script>
    // Định dạng tiền tệ VNĐ
    function formatVND(amount) {
      return amount.toString().replace(/\B(?=(\d{3})+(?!\d))/g, '.') + 'đ';
    }

    // Dữ liệu 5 danh mục chính & sản phẩm thực tế với ảnh Google Drive khách cung cấp
    const PRODUCT_CATEGORIES = [
      {
        id: 'cat-cua-cong',
        title: 'Cửa & Cổng Cơ Khí',
        subLinks: [
          { key: 'cua-cong-nghe-thuat', label: 'Cửa cổng sắt nghệ thuật' },
          { key: 'cua-di-sat-hop', label: 'Cửa đi sắt hộp, cửa kính khung thép' },
          { key: 'cua-cuon-cua-keo', label: 'Cửa cuốn, cửa kéo' }
        ],
        products: [
          {
            id: 'sp-01',
            subKey: 'cua-cong-nghe-thuat',
            name: 'Cửa Cổng Sắt Nghệ Thuật CNC Hoa Văn 2 Cánh',
            driveId: '1yQLMmEfLmMn1oeWYh097cYkVDc7hXmwz',
            price: 1550000,
            oldPrice: 1850000,
            discount: 16,
            unit: 'm²',
            specs: 'Thép tấm cắt CNC dày 3mm – 5mm, khung bao sắt hộp 40x80x1.4mm, sơn 2 thành phần chống gỉ bền màu.'
          },
          {
            id: 'sp-02',
            subKey: 'cua-di-sat-hop',
            name: 'Cửa Đi Sắt Hộp, Cửa Kính Khung Thép Cao Cấp',
            driveId: '1FM2ypKfD6I6fZ99ookG75-Xis7kCjXKQ',
            price: 1150000,
            oldPrice: 1350000,
            discount: 15,
            unit: 'm²',
            specs: 'Sắt hộp mạ kẽm Hòa Phát 40x80 dày 1.4ly kết hợp kính cường lực 8mm – 10mm, bản lề cối chịu lực.'
          },
          {
            id: 'sp-03',
            subKey: 'cua-cuon-cua-keo',
            name: 'Cửa Cuốn Khe Thoáng & Cửa Kéo Đài Loan',
            driveId: '1ndS5wUl2SjuiKtV_WIeMGa23k0pD7EkU',
            price: 780000,
            oldPrice: 920000,
            discount: 15,
            unit: 'm²',
            specs: 'Thi công lắp đặt cửa cuốn Đức tự động, cửa cuốn tấm liền và cửa kéo Đài Loan vận hành êm ái.'
          },
          {
            id: 'sp-04',
            subKey: 'cua-cong-nghe-thuat',
            name: 'Cửa Cổng Sắt Mỹ Thuật 4 Cánh Sơn Tĩnh Điện',
            driveId: '1yQLMmEfLmMn1oeWYh097cYkVDc7hXmwz',
            price: 1680000,
            oldPrice: 1980000,
            discount: 15,
            unit: 'm²',
            specs: 'Thiết kế theo kích thước phong thủy, họa tiết sắt rèn mỹ thuật sang trọng cho nhà phố và biệt thự.'
          }
        ]
      },
      {
        id: 'cat-mai-che',
        title: 'Mái Che & Khung Nhà Xưởng',
        subLinks: [
          { key: 'mai-hien-mai-vom', label: 'Mái hiên, mái vòm, mái bạt kéo' },
          { key: 'mai-ton-chong-nong', label: 'Mái tôn chống nóng, mái kính lấy sáng' },
          { key: 'nha-khung-thep', label: 'Nhà khung thép dân dụng, nhà tiền chế nhỏ' }
        ],
        products: [
          {
            id: 'sp-05',
            subKey: 'mai-hien-mai-vom',
            name: 'Mái Hiên, Mái Vòm & Mái Bạt Kéo Lượn Sóng',
            driveId: '13FJRoOSBTj8mIikDrNu6Kw64VEfQUqyN',
            price: 320000,
            oldPrice: 380000,
            discount: 16,
            unit: 'm²',
            specs: 'Khung sắt hộp mạ kẽm chắc chắn, bạt Hàn Quốc chống nắng mưa, dễ dàng thu gọn linh hoạt.'
          },
          {
            id: 'sp-06',
            subKey: 'mai-ton-chong-nong',
            name: 'Mái Tôn Chống Nóng & Mái Kính Lấy Sáng Khung Thép',
            driveId: '1228KqighTJNGmQ6WS0IxBnCIiKiFbgmP',
            price: 420000,
            oldPrice: 490000,
            discount: 14,
            unit: 'm²',
            specs: 'Tôn xốp PU 3 lớp Hoa Sen/Đông Á cách nhiệt tốt hoặc mái kính cường lực 10ly khung sắt hộp sơn chống gỉ.'
          },
          {
            id: 'sp-07',
            subKey: 'nha-khung-thep',
            name: 'Thi Công Nhà Khung Thép Dân Dụng, Nhà Tiền Chế Nhỏ',
            driveId: '1vnHaHW4ajf3ypCTwAz5WpDGBfQGidnup',
            price: 1650000,
            oldPrice: 1900000,
            discount: 13,
            unit: 'm²',
            specs: 'Kết cấu thép chữ I, xà gồ C chuẩn kỹ thuật, phù hợp nhà xưởng nhỏ, kho hàng, quán cafe và nhà trọ.'
          },
          {
            id: 'sp-08',
            subKey: 'mai-ton-chong-nong',
            name: 'Mái Tôn Giấu Máng & Đóng Tôn Chống Thấm Tường',
            driveId: '1CHJ-ykyrYvZTBD0K5igXwrhGhmxxpFy0',
            price: 290000,
            oldPrice: 350000,
            discount: 17,
            unit: 'm²',
            specs: 'Thi công đóng tôn chống thấm mặt tường hông nhà, bắn keo chống dột kỹ lưỡng, bảo hành chống thấm.'
          }
        ]
      },
      {
        id: 'cat-cau-thang',
        title: 'Cầu Thang & Lan Can',
        subLinks: [
          { key: 'cau-thang-sat', label: 'Cầu thang sắt thoát hiểm, cầu thang xương cá' },
          { key: 'lan-can-ban-cong', label: 'Lan can ban công sắt mỹ thuật, lan can kính' }
        ],
        products: [
          {
            id: 'sp-09',
            subKey: 'cau-thang-sat',
            name: 'Cầu Thang Sắt Thoát Hiểm & Cầu Thang Xương Cá',
            driveId: '190KtU7NUvP6B141WtCbWIht1Rhx96c-i',
            price: 1380000,
            oldPrice: 1620000,
            discount: 15,
            unit: 'md',
            specs: 'Khung xương thép hộp dày 1.8ly – 2ly chịu tải lớn, mâm bậc tôn nhám chống trượt hoặc ốp gỗ tự nhiên.'
          },
          {
            id: 'sp-10',
            subKey: 'lan-can-ban-cong',
            name: 'Lan Can Ban Công Sắt Mỹ Thuật & Tay Vịn Thép/Inox',
            driveId: '1SAT3NM6dZaZkaQP3x_0yEjbC2m2RgQ_6',
            price: 890000,
            oldPrice: 1050000,
            discount: 15,
            unit: 'md',
            specs: 'Hoa văn sắt mỹ thuật uốn tinh xảo hoặc kính cường lực tay vịn thép/inox 304 bền đẹp ngoài trời.'
          },
          {
            id: 'sp-11',
            subKey: 'cau-thang-sat',
            name: 'Cầu Thang Sắt Hộp Mặt Bậc Gỗ Nhà Phố Đà Nẵng',
            driveId: '1h5w6T6OysOgf0zCzjgbGemX5mAMXGqEW',
            price: 1750000,
            oldPrice: 2050000,
            discount: 15,
            unit: 'md',
            specs: 'Thiết kế gọn gàng tiết kiệm diện tích, kết hợp bậc gỗ ấm cúng và lan can sắt sơn tĩnh điện đen mờ.'
          },
          {
            id: 'sp-12',
            subKey: 'lan-can-ban-cong',
            name: 'Lan Can Kính Cường Lực Khung Thép Sơn Tĩnh Điện',
            driveId: '1SAT3NM6dZaZkaQP3x_0yEjbC2m2RgQ_6',
            price: 1150000,
            oldPrice: 1350000,
            discount: 15,
            unit: 'md',
            specs: 'Kính cường lực 10mm trong suốt kết hợp trụ thép/inox chống gỉ, mang lại không gian ban công hiện đại.'
          }
        ]
      },
      {
        id: 'cat-hang-rao',
        title: 'Hàng Rào & Khung Bảo Vệ',
        subLinks: [
          { key: 'hang-rao-sat', label: 'Hàng rào sắt chống trộm, hàng rào nghệ thuật' },
          { key: 'khung-bao-ve', label: 'Khung bảo vệ cửa sổ, chuồng cọp ban công' }
        ],
        products: [
          {
            id: 'sp-13',
            subKey: 'hang-rao-sat',
            name: 'Hàng Rào Sắt Chống Trộm & Hàng Rào Nghệ Thuật',
            driveId: '17w8imITOdCyJ6uju3D1TDf_uOxiylzQU',
            price: 720000,
            oldPrice: 850000,
            discount: 15,
            unit: 'm²',
            specs: 'Sắt hộp mạ kẽm kết hợp mũi giáo chống trộm và hoa văn rèn mỹ thuật, sơn lót chống gỉ 2 lớp.'
          },
          {
            id: 'sp-14',
            subKey: 'khung-bao-ve',
            name: 'Khung Bảo Vệ Cửa Sổ & Chuồng Cọp Ban Công',
            driveId: '1sPrA80Si5m6dcH59JHfAxbQFP-0wRDfI',
            price: 580000,
            oldPrice: 680000,
            discount: 15,
            unit: 'm²',
            specs: 'Sắt hộp vuông 16x16 hoặc 20x20 dày 1.2ly, có thiết kế cửa thoát hiểm an toàn theo tiêu chuẩn PCCC.'
          },
          {
            id: 'sp-15',
            subKey: 'hang-rao-sat',
            name: 'Hàng Rào Sắt Hộp Mạ Kẽm Đơn Giản Hiện Đại',
            driveId: '17w8imITOdCyJ6uju3D1TDf_uOxiylzQU',
            price: 650000,
            oldPrice: 760000,
            discount: 14,
            unit: 'm²',
            specs: 'Kiểu dáng thanh dọc ngang tinh giản, phù hợp nhà phố hiện đại, sân vườn và mặt tiền kinh doanh.'
          },
          {
            id: 'sp-16',
            subKey: 'khung-bao-ve',
            name: 'Khung Sắt Bảo Vệ Giếng Trời & Sân Thượng',
            driveId: '1sPrA80Si5m6dcH59JHfAxbQFP-0wRDfI',
            price: 620000,
            oldPrice: 730000,
            discount: 15,
            unit: 'm²',
            specs: 'Chống trộm hiệu quả, kết hợp mái lấy sáng hoặc thông gió tự nhiên cho khu vực giếng trời nhà phố.'
          }
        ]
      },
      {
        id: 'cat-theo-yeu-cau',
        title: 'Cơ Khí Dân Dụng Theo Yêu Cầu',
        subLinks: [
          { key: 'ke-sat-ban-ghe', label: 'Gia công kệ sắt, bàn ghế khung sắt mặt gỗ' },
          { key: 'co-khi-ban-ve', label: 'Hạng mục cơ khí đặc thù theo bản vẽ' }
        ],
        products: [
          {
            id: 'sp-17',
            subKey: 'ke-sat-ban-ghe',
            name: 'Gia Công Kệ Sắt, Bàn Ghế Khung Sắt Mặt Gỗ Công Nghiệp',
            driveId: '1IbsrHSdhjPf1MgXK4LHzQIZhcfjA_Fcv',
            price: 1450000,
            oldPrice: 1750000,
            discount: 17,
            unit: 'bộ',
            specs: 'Khung sắt hộp sơn tĩnh điện chống bong tróc kết hợp gỗ cao su/gỗ thông ghép chuẩn phong cách Industrial.'
          },
          {
            id: 'sp-18',
            subKey: 'co-khi-ban-ve',
            name: 'Gia Công Cơ Khí Đặc Thù Theo Bản Vẽ Kiến Trúc Sư',
            driveId: '1V_Vc2kX9WMdnLwVuTe9c2SSwzNkcBfmq',
            price: 950000,
            oldPrice: 1120000,
            discount: 15,
            unit: 'm²',
            specs: 'Nhận gia công chính xác theo bản vẽ CAD/3D của kiến trúc sư và chủ đầu tư, nghiệm thu chuẩn kích thước.'
          },
          {
            id: 'sp-19',
            subKey: 'ke-sat-ban-ghe',
            name: 'Kệ Trưng Bày & Nội Thất Khung Sắt Quán Cafe, Showroom',
            driveId: '1IbsrHSdhjPf1MgXK4LHzQIZhcfjA_Fcv',
            price: 1850000,
            oldPrice: 2200000,
            discount: 16,
            unit: 'bộ',
            specs: 'Thiết kế theo kích thước mặt bằng thực tế, chịu lực tốt, thẩm mỹ sắc nét, giao lắp tận nơi tại Đà Nẵng.'
          },
          {
            id: 'sp-20',
            subKey: 'co-khi-ban-ve',
            name: 'Khung Sắt Kết Cấu, Bảng Hiệu & Hạng Mục Công Trình',
            driveId: '1V_Vc2kX9WMdnLwVuTe9c2SSwzNkcBfmq',
            price: 1100000,
            oldPrice: 1300000,
            discount: 15,
            unit: 'm²',
            specs: 'Thi công khung bảng hiệu, giàn thép kỹ thuật, gác lửng khung thép và các chi tiết cơ khí theo đặt hàng.'
          }
        ]
      }
    ];

    // Danh sách phẳng tất cả sản phẩm để tìm kiếm và thêm vào giỏ
    const ALL_PRODUCTS = PRODUCT_CATEGORIES.flatMap(cat =>
      cat.products.map(p => ({ ...p, categoryTitle: cat.title, categoryId: cat.id }))
    );

    // Dữ liệu 3 bài viết công trình trang chủ (dùng đúng 3 ảnh Drive khách cung cấp)
    const ARTICLES = [
      {
        id: 'art-1',
        category: 'cong-trinh',
        categoryLabel: 'Công trình thực tế',
        date: '25/11/2026',
        title: 'Hoàn Thiện Công Trình Cửa Cổng & Kết Cấu Cơ Khí Dân Dụng Tại Đà Nẵng',
        driveId: '1dSK_gwctnKDv6xjClWk8Re87MgrYqDO6',
        excerpt: 'Cơ Khí DƯƠNG LỄ vừa bàn giao hoàn thiện hạng mục gia công lắp đặt cơ khí với độ chính xác cao, sơn hoàn thiện sắc nét chống chịu thời tiết biển Đà Nẵng.',
        content: 'Công trình được đội ngũ thợ Cơ Khí DƯƠNG LỄ trực tiếp đo đạc, gia công tại xưởng bằng sắt hộp mạ kẽm chính hãng, xử lý mối hàn mịn và phủ sơn 2 thành phần chống gỉ. Toàn bộ quá trình thi công đảm bảo an toàn, vệ sinh sạch sẽ và bàn giao đúng tiến độ cam kết với gia chủ tại TP. Đà Nẵng.'
      },
      {
        id: 'art-2',
        category: 'tu-van',
        categoryLabel: 'Tư vấn kỹ thuật',
        date: '18/11/2026',
        title: 'Kinh Nghiệm Chọn Vật Tư Sắt Thép Bền Đẹp, Chống Gỉ Cho Nhà Phố Miền Trung',
        driveId: '1wqZSPWXHRC1RcdGT1rPBIik92xuXa-lt',
        excerpt: 'Khí hậu ven biển Đà Nẵng có độ ẩm và hơi muối cao, việc chọn đúng độ dày sắt hộp mạ kẽm và quy trình sơn chống gỉ sẽ giúp công trình bền trên 15 năm.',
        content: 'Khi thi công cửa cổng, mái che, lan can hay khung bảo vệ tại Đà Nẵng, gia chủ nên ưu tiên sắt hộp mạ kẽm dày từ 1.2mm – 1.8mm (Hòa Phát, Hoa Sen), kết hợp sơn lót Epoxy hoặc sơn 2 thành phần. Cơ Khí DƯƠNG LỄ luôn tư vấn minh bạch từng loại vật tư để khách hàng dễ dàng lựa chọn phù hợp ngân sách.'
      },
      {
        id: 'art-3',
        category: 'bao-gia',
        categoryLabel: 'Kinh nghiệm & Báo giá',
        date: '10/11/2026',
        title: 'Báo Giá Thi Công Mái Che, Nhà Tiền Chế & Đóng Tôn Chống Thấm Đà Nẵng 2026',
        driveId: '1BPml5vs1xMMSX2uvaie3AvTNYCOUg57r',
        excerpt: 'Tổng hợp chi phí thi công mái tôn chống nóng, nhà thép tiền chế quán cafe – nhà hàng và đóng tôn chống thấm tường trọn gói giá xưởng mới nhất.',
        content: 'Chi phí thi công cơ khí phụ thuộc vào diện tích, độ dày khung thép và chủng loại tôn/kính. Với lợi thế gia công trực tiếp không qua trung gian, Cơ Khí DƯƠNG LỄ hỗ trợ khảo sát đo đạc hoàn toàn miễn phí tận công trình tại các quận Hải Châu, Sơn Trà, Ngũ Hành Sơn, Thanh Khê, Liên Chiểu, Cẩm Lệ và Hòa Vang.'
      }
    ];

    // Trạng thái giỏ hàng
    let cart = [];

    // ============================================================
    // 1. RENDER CÁC DANH MỤC SẢN PHẨM (2 CỘT TRÊN MOBILE, 4 CỘT PC)
    // ============================================================
    function renderProductSections() {
      const container = document.getElementById('productSectionsContainer');
      container.innerHTML = PRODUCT_CATEGORIES.map(cat => `
        <section id="${cat.id}" class="site-container scroll-mt-28">
          <!-- Tiêu đề danh mục chuẩn Flatsome -->
          <div class="flex flex-col md:flex-row md:items-center md:justify-between gap-2 pb-2.5 mb-4 border-b-2 border-slate-200">
            <h2 class="text-base sm:text-xl font-extrabold uppercase tracking-tight" style="color: var(--brand-primary);">
              ${cat.title}
            </h2>
            <div class="flex flex-wrap items-center gap-x-3 gap-y-1 text-[11.5px] sm:text-xs text-slate-500">
              ${cat.subLinks.map(sub => `
                <button
                  type="button"
                  onclick="filterCategorySub('${cat.id}', '${sub.key}')"
                  class="hover:text-amber-700 font-medium transition text-left"
                >
                  ${sub.label}
                </button>
              `).join('<span class="text-slate-300">|</span>')}
              <button
                type="button"
                onclick="filterCategorySub('${cat.id}', 'all')"
                class="font-bold hover:underline"
                style="color: var(--brand-accent);"
              >
                Xem tất cả
              </button>
            </div>
          </div>

          <!-- Lưới sản phẩm: 2 cột trên điện thoại, 3 cột tablet, 4 cột máy tính -->
          <div id="grid-${cat.id}" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4 lg:gap-5">
            ${cat.products.map(p => renderProductCard(p)).join('')}
          </div>
        </section>
      `).join('');
    }

    function renderProductCard(p) {
      return `
        <article
          data-sub="${p.subKey}"
          class="bg-white border border-slate-200 rounded-xl overflow-hidden shadow-sm hover:shadow-md transition flex flex-col justify-between"
        >
          <div>
            <!-- Khung ảnh sản phẩm + Giảm giá % góc trên bên trái -->
            <div
              onclick="openProductModal('${p.id}')"
              class="relative aspect-[4/3] w-full overflow-hidden bg-slate-100 cursor-pointer"
            >
              <span
                class="absolute top-2 left-2 z-10 px-2 py-0.5 rounded-md text-[11px] sm:text-xs font-extrabold text-white shadow"
                style="background-color: var(--sale-badge);"
              >
                -${p.discount}%
              </span>
              <img
                src="https://lh3.googleusercontent.com/d/${p.driveId}=w800"
                alt="${p.name}"
                loading="lazy"
                onerror="handleDriveImgError(this, '${p.driveId}', '${encodeURIComponent(p.name.slice(0, 24))}')"
                class="w-full h-full object-cover hover:scale-105 transition duration-300"
              />
            </div>

            <!-- Nội dung sản phẩm: Tên hiển thị đầy đủ không cắt chữ, không tràn viền -->
            <div class="p-2.5 sm:p-3.5">
              <h3
                onclick="openProductModal('${p.id}')"
                class="text-[12.5px] sm:text-sm font-bold text-slate-800 hover:text-amber-700 leading-snug break-words cursor-pointer"
              >
                ${p.name}
              </h3>

              <!-- Giá bán & giá gốc -->
              <div class="mt-2 flex flex-wrap items-baseline gap-x-2 gap-y-0.5">
                <span class="text-xs sm:text-base font-extrabold text-red-600">
                  ${formatVND(p.price)}<span class="text-[10.5px] sm:text-xs font-semibold text-slate-500">/${p.unit}</span>
                </span>
                <span class="text-[10.5px] sm:text-xs text-slate-400 line-through">
                  ${formatVND(p.oldPrice)}
                </span>
              </div>
            </div>
          </div>

          <!-- Nút thao tác gọn gàng -->
          <div class="px-2.5 pb-2.5 sm:px-3.5 sm:pb-3.5 pt-1 flex items-center gap-1.5 sm:gap-2">
            <button
              type="button"
              onclick="addToCart('${p.id}')"
              class="flex-1 py-2 px-2 rounded-lg text-[11px] sm:text-xs font-bold text-white transition flex items-center justify-center gap-1"
              style="background-color: var(--brand-primary);"
            >
              <i class="fa-solid fa-cart-plus"></i>
              <span>Thêm dự toán</span>
            </button>
            <button
              type="button"
              onclick="openProductModal('${p.id}')"
              aria-label="Xem chi tiết ${p.name}"
              class="py-2 px-2.5 rounded-lg border border-slate-200 bg-slate-50 hover:bg-slate-100 text-slate-700 text-[11px] sm:text-xs font-semibold transition"
            >
              Chi tiết
            </button>
          </div>
        </article>
      `;
    }

    // Lọc nhanh theo danh mục con trong từng nhóm
    function filterCategorySub(catId, subKey) {
      const grid = document.getElementById('grid-' + catId);
      if (!grid) return;
      const cards = grid.querySelectorAll('article');
      cards.forEach(card => {
        if (subKey === 'all' || card.dataset.sub === subKey) {
          card.classList.remove('hidden');
        } else {
          card.classList.add('hidden');
        }
      });
    }

    function highlightSubCategory(subKey) {
      const cat = PRODUCT_CATEGORIES.find(c => c.subLinks.some(s => s.key === subKey));
      if (cat) {
        filterCategorySub(cat.id, subKey);
      }
    }

    // ============================================================
    // 2. RENDER BÀI VIẾT & BỘ LỌC DANH MỤC BÀI VIẾT TRANG CHỦ
    // ============================================================
    function renderArticles(filterKey = 'all') {
      const grid = document.getElementById('articlesGrid');
      const filtered = filterKey === 'all' ? ARTICLES : ARTICLES.filter(a => a.category === filterKey);

      grid.innerHTML = filtered.map(art => `
        <article class="bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col justify-between">
          <div>
            <div onclick="openArticleModal('${art.id}')" class="aspect-[16/10] w-full overflow-hidden bg-slate-100 cursor-pointer">
              <img
                src="https://lh3.googleusercontent.com/d/${art.driveId}=w900"
                alt="${art.title}"
                loading="lazy"
                onerror="handleDriveImgError(this, '${art.driveId}', 'Bai+Viet+Cong+Trinh')"
                class="w-full h-full object-cover hover:scale-105 transition duration-300"
              />
            </div>
            <div class="p-4">
              <div class="flex items-center justify-between text-[11px] font-semibold text-slate-500 mb-1.5">
                <span style="color: var(--brand-accent);">${art.categoryLabel}</span>
                <span><i class="fa-regular fa-calendar mr-1"></i>${art.date}</span>
              </div>
              <h3 onclick="openArticleModal('${art.id}')" class="text-sm sm:text-base font-bold text-slate-800 hover:text-amber-700 leading-snug cursor-pointer">
                ${art.title}
              </h3>
              <p class="mt-2 text-xs sm:text-sm text-slate-600 leading-relaxed">
                ${art.excerpt}
              </p>
            </div>
          </div>
          <div class="px-4 pb-4">
            <button
              type="button"
              onclick="openArticleModal('${art.id}')"
              class="text-xs font-bold hover:underline inline-flex items-center gap-1"
              style="color: var(--brand-primary);"
            >
              <span>Đọc bài viết</span>
              <i class="fa-solid fa-arrow-right text-[10px]"></i>
            </button>
          </div>
        </article>
      `).join('');
    }

    // ============================================================
    // 3. HERO BANNER SLIDER (2 SLIDE TỰ TRƯỢT + HỖ TRỢ VUỐT MOBILE)
    // ============================================================
    let currentSlide = 0;
    const totalSlides = 2;
    let slideInterval = null;

    function updateHeroSlider(index) {
      currentSlide = (index + totalSlides) % totalSlides;
      const track = document.getElementById('heroTrack');
      track.style.transform = `translateX(-${currentSlide * 100}%)`;

      document.querySelectorAll('.hero-dot').forEach((dot, idx) => {
        if (idx === currentSlide) {
          dot.classList.add('w-6', 'bg-amber-400');
          dot.classList.remove('w-2.5', 'bg-white/50');
        } else {
          dot.classList.remove('w-6', 'bg-amber-400');
          dot.classList.add('w-2.5', 'bg-white/50');
        }
      });
    }

    function startHeroAutoSlide() {
      stopHeroAutoSlide();
      slideInterval = setInterval(() => updateHeroSlider(currentSlide + 1), 5000);
    }

    function stopHeroAutoSlide() {
      if (slideInterval) clearInterval(slideInterval);
    }

    // ============================================================
    // 4. MODAL XEM CHI TIẾT SẢN PHẨM & BÀI VIẾT
    // ============================================================
    function openProductModal(productId) {
      const p = ALL_PRODUCTS.find(item => item.id === productId);
      if (!p) return;

      document.getElementById('modalTitle').textContent = p.name;
      document.getElementById('modalBody').innerHTML = `
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-5 items-start">
          <div class="relative rounded-xl overflow-hidden border border-slate-200 aspect-[4/3] bg-slate-100">
            <span class="absolute top-2.5 left-2.5 px-2.5 py-0.5 rounded-md text-xs font-extrabold text-white" style="background-color: var(--sale-badge);">
              -${p.discount}%
            </span>
            <img
              src="https://lh3.googleusercontent.com/d/${p.driveId}=w1000"
              alt="${p.name}"
              onerror="handleDriveImgError(this, '${p.driveId}', 'San+Pham')"
              class="w-full h-full object-cover"
            />
          </div>
          <div class="space-y-3">
            <div class="text-xs font-semibold uppercase tracking-wide text-slate-500">${p.categoryTitle}</div>
            <div class="flex items-baseline gap-2.5">
              <span class="text-xl font-extrabold text-red-600">${formatVND(p.price)}/${p.unit}</span>
              <span class="text-sm text-slate-400 line-through">${formatVND(p.oldPrice)}</span>
            </div>
            <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
              <strong>Thông số &amp; Quy cách:</strong> ${p.specs}
            </p>
            <div class="p-3 rounded-xl bg-slate-50 border border-slate-200 text-xs text-slate-600 space-y-1">
              <div><i class="fa-solid fa-check text-emerald-600 mr-1.5"></i>Khảo sát &amp; đo đạc miễn phí tại TP. Đà Nẵng</div>
              <div><i class="fa-solid fa-check text-emerald-600 mr-1.5"></i>Gia công trực tiếp tại xưởng Cơ Khí DƯƠNG LỄ</div>
              <div><i class="fa-solid fa-check text-emerald-600 mr-1.5"></i>Bảo hành kết cấu và sơn hoàn thiện dài hạn</div>
            </div>
            <div class="flex flex-wrap gap-2 pt-1">
              <button
                type="button"
                onclick="addToCart('${p.id}'); closeDetailModal();"
                class="flex-1 py-2.5 px-4 rounded-lg text-white text-xs sm:text-sm font-bold transition"
                style="background-color: var(--brand-primary);"
              >
                <i class="fa-solid fa-cart-plus mr-1.5"></i>Thêm vào giỏ dự toán
              </button>
              <a
                href="tel:0765255557"
                class="py-2.5 px-4 rounded-lg text-white text-xs sm:text-sm font-bold transition"
                style="background-color: var(--brand-accent);"
              >
                <i class="fa-solid fa-phone mr-1"></i>0765.255.557
              </a>
            </div>
          </div>
        </div>
      `;

      const modal = document.getElementById('detailModal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function openArticleModal(articleId) {
      const art = ARTICLES.find(a => a.id === articleId);
      if (!art) return;

      document.getElementById('modalTitle').textContent = art.title;
      document.getElementById('modalBody').innerHTML = `
        <div class="space-y-4">
          <div class="rounded-xl overflow-hidden border border-slate-200 aspect-[16/9] bg-slate-100">
            <img
              src="https://lh3.googleusercontent.com/d/${art.driveId}=w1000"
              alt="${art.title}"
              onerror="handleDriveImgError(this, '${art.driveId}', 'Cong+Trinh')"
              class="w-full h-full object-cover"
            />
          </div>
          <div class="flex items-center gap-3 text-xs text-slate-500 font-semibold">
            <span style="color: var(--brand-accent);">${art.categoryLabel}</span>
            <span>•</span>
            <span>${art.date}</span>
          </div>
          <p class="text-sm text-slate-700 leading-relaxed font-medium">${art.excerpt}</p>
          <p class="text-sm text-slate-600 leading-relaxed">${art.content}</p>
          <div class="pt-3 border-t border-slate-200 flex flex-wrap items-center justify-between gap-3">
            <span class="text-xs text-slate-500">Cần tư vấn công trình tương tự tại Đà Nẵng?</span>
            <a
              href="tel:0765255557"
              class="inline-flex items-center gap-1.5 px-4 py-2 rounded-lg text-white text-xs font-bold"
              style="background-color: var(--brand-accent);"
            >
              <i class="fa-solid fa-phone"></i>Gọi 0765.255.557
            </a>
          </div>
        </div>
      `;

      const modal = document.getElementById('detailModal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeDetailModal() {
      const modal = document.getElementById('detailModal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    // ============================================================
    // 5. GIỎ HÀNG / DỰ TOÁN
    // ============================================================
    function addToCart(productId) {
      const product = ALL_PRODUCTS.find(p => p.id === productId);
      if (!product) return;

      const existing = cart.find(item => item.id === productId);
      if (existing) {
        existing.qty += 1;
      } else {
        cart.push({ ...product, qty: 1 });
      }
      updateCartUI();
      showToast('Đã thêm "' + product.name + '" vào giỏ dự toán!');
    }

    function changeCartQty(productId, delta) {
      const item = cart.find(i => i.id === productId);
      if (!item) return;
      item.qty += delta;
      if (item.qty <= 0) {
        cart = cart.filter(i => i.id !== productId);
      }
      updateCartUI();
    }

    function updateCartUI() {
      const totalCount = cart.reduce((sum, item) => sum + item.qty, 0);
      const totalMoney = cart.reduce((sum, item) => sum + item.price * item.qty, 0);

      document.getElementById('cartCountBadge').textContent = totalCount;
      document.getElementById('cartTotalText').textContent = formatVND(totalMoney);

      const container = document.getElementById('cartItemsContainer');
      if (cart.length === 0) {
        container.innerHTML = `
          <div class="text-center py-12 text-slate-400 space-y-2">
            <i class="fa-solid fa-cart-shopping text-3xl opacity-40"></i>
            <p class="text-sm font-medium text-slate-500">Chưa có hạng mục nào trong giỏ dự toán.</p>
            <p class="text-xs">Hãy chọn sản phẩm để tính chi phí tham khảo nhanh.</p>
          </div>
        `;
        return;
      }

      container.innerHTML = cart.map(item => `
        <div class="flex gap-3 p-2.5 rounded-xl border border-slate-200 bg-white">
          <img
            src="https://lh3.googleusercontent.com/d/${item.driveId}=w250"
            alt="${item.name}"
            onerror="handleDriveImgError(this, '${item.driveId}', 'SP')"
            class="w-16 h-16 rounded-lg object-cover shrink-0 bg-slate-100"
          />
          <div class="flex-1 min-w-0">
            <div class="text-xs font-bold text-slate-800 leading-snug break-words">${item.name}</div>
            <div class="text-xs font-extrabold text-red-600 mt-1">${formatVND(item.price)}/${item.unit}</div>
            <div class="flex items-center gap-2 mt-2">
              <button type="button" onclick="changeCartQty('${item.id}', -1)" class="w-6 h-6 rounded border border-slate-300 text-xs font-bold hover:bg-slate-100">-</button>
              <span class="text-xs font-bold min-w-[20px] text-center">${item.qty}</span>
              <button type="button" onclick="changeCartQty('${item.id}', 1)" class="w-6 h-6 rounded border border-slate-300 text-xs font-bold hover:bg-slate-100">+</button>
              <span class="text-[11px] text-slate-400">(${item.unit})</span>
            </div>
          </div>
        </div>
      `).join('');
    }

    function openCartDrawer() {
      const overlay = document.getElementById('cartDrawerOverlay');
      overlay.classList.remove('hidden');
      overlay.classList.add('flex');
    }

    function closeCartDrawer() {
      const overlay = document.getElementById('cartDrawerOverlay');
      overlay.classList.add('hidden');
      overlay.classList.remove('flex');
    }

    // ============================================================
    // 6. TÌM KIẾM SẢN PHẨM TRỰC TIẾP TRÊN HEADER
    // ============================================================
    function setupSearch() {
      const input = document.getElementById('headerSearchInput');
      const dropdown = document.getElementById('searchResultsDropdown');
      const form = document.getElementById('headerSearchForm');

      function runSearch(query) {
        const q = query.trim().toLowerCase();
        if (!q) {
          dropdown.classList.add('hidden');
          dropdown.innerHTML = '';
          return;
        }
        const matches = ALL_PRODUCTS.filter(p =>
          p.name.toLowerCase().includes(q) || p.categoryTitle.toLowerCase().includes(q)
        );

        if (matches.length === 0) {
          dropdown.innerHTML = `<div class="p-4 text-xs text-slate-500 text-center">Không tìm thấy sản phẩm phù hợp với "${query}".</div>`;
        } else {
          dropdown.innerHTML = matches.slice(0, 6).map(p => `
            <button
              type="button"
              onclick="openProductModal('${p.id}'); document.getElementById('searchResultsDropdown').classList.add('hidden');"
              class="w-full flex items-center gap-3 p-2.5 hover:bg-slate-50 border-b border-slate-100 text-left transition"
            >
              <img
                src="https://lh3.googleusercontent.com/d/${p.driveId}=w200"
                alt="${p.name}"
                onerror="handleDriveImgError(this, '${p.driveId}', 'SP')"
                class="w-11 h-11 rounded-md object-cover shrink-0 bg-slate-100"
              />
              <div class="min-w-0 flex-1">
                <div class="text-xs font-bold text-slate-800 leading-snug break-words">${p.name}</div>
                <div class="text-xs font-bold text-red-600 mt-0.5">${formatVND(p.price)}/${p.unit}</div>
              </div>
            </button>
          `).join('');
        }
        dropdown.classList.remove('hidden');
      }

      input.addEventListener('input', e => runSearch(e.target.value));
      form.addEventListener('submit', e => {
        e.preventDefault();
        runSearch(input.value);
      });

      document.addEventListener('click', e => {
        if (!form.contains(e.target) && !dropdown.contains(e.target)) {
          dropdown.classList.add('hidden');
        }
      });
    }

    // ============================================================
    // 7. MENU MOBILE & THÔNG BÁO TOAST
    // ============================================================
    function openMobileMenu() {
      document.getElementById('mobileMenuOverlay').classList.remove('hidden');
    }

    function closeMobileMenu() {
      document.getElementById('mobileMenuOverlay').classList.add('hidden');
    }

    function toggleMobileSub(btn) {
      const sub = btn.nextElementSibling;
      const icon = btn.querySelector('i');
      if (sub) {
        sub.classList.toggle('hidden');
        if (icon) icon.classList.toggle('rotate-180');
      }
    }

    let toastTimer = null;
    function showToast(msg) {
      const toast = document.getElementById('toastMessage');
      document.getElementById('toastText').textContent = msg;
      toast.classList.remove('hidden');
      toast.classList.add('flex');
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => {
        toast.classList.add('hidden');
        toast.classList.remove('flex');
      }, 3200);
    }

    // ============================================================
    // 8. KHỞI TẠO TOÀN BỘ SỰ KIỆN KHI TRANG TẢI XONG
    // ============================================================
    window.addEventListener('DOMContentLoaded', () => {
      renderProductSections();
      renderArticles('all');
      updateCartUI();
      setupSearch();
      startHeroAutoSlide();

      // Điều khiển Banner Slider
      document.getElementById('heroPrevBtn').addEventListener('click', () => {
        updateHeroSlider(currentSlide - 1);
        startHeroAutoSlide();
      });
      document.getElementById('heroNextBtn').addEventListener('click', () => {
        updateHeroSlider(currentSlide + 1);
        startHeroAutoSlide();
      });
      document.querySelectorAll('.hero-dot').forEach(dot => {
        dot.addEventListener('click', () => {
          updateHeroSlider(parseInt(dot.dataset.slide, 10));
          startHeroAutoSlide();
        });
      });

      // Hỗ trợ vuốt cảm ứng trên banner điện thoại
      const sliderEl = document.getElementById('heroSlider');
      let touchStartX = 0;
      sliderEl.addEventListener('touchstart', e => {
        touchStartX = e.touches[0].clientX;
        stopHeroAutoSlide();
      }, { passive: true });
      sliderEl.addEventListener('touchend', e => {
        const diff = touchStartX - e.changedTouches[0].clientX;
        if (Math.abs(diff) > 40) {
          updateHeroSlider(diff > 0 ? currentSlide + 1 : currentSlide - 1);
        }
        startHeroAutoSlide();
      }, { passive: true });

      // Bộ lọc danh mục bài viết trang chủ
      document.querySelectorAll('.article-tab').forEach(tab => {
        tab.addEventListener('click', () => {
          document.querySelectorAll('.article-tab').forEach(t => {
            t.style.backgroundColor = '';
            t.classList.remove('text-white');
            t.classList.add('bg-white', 'border', 'border-slate-200', 'text-slate-700');
          });
          tab.style.backgroundColor = 'var(--brand-primary)';
          tab.classList.add('text-white');
          tab.classList.remove('bg-white', 'border', 'border-slate-200', 'text-slate-700');
          renderArticles(tab.dataset.filter);
        });
      });

      // Menu mobile & Giỏ hàng & Modal
      document.getElementById('mobileMenuBtn').addEventListener('click', openMobileMenu);
      document.getElementById('mobileMenuCloseBtn').addEventListener('click', closeMobileMenu);
      document.getElementById('mobileMenuOverlay').addEventListener('click', e => {
        if (e.target.id === 'mobileMenuOverlay') closeMobileMenu();
      });

      document.getElementById('cartOpenBtn').addEventListener('click', openCartDrawer);
      document.getElementById('cartCloseBtn').addEventListener('click', closeCartDrawer);
      document.getElementById('cartDrawerOverlay').addEventListener('click', e => {
        if (e.target.id === 'cartDrawerOverlay') closeCartDrawer();
      });

      document.getElementById('cartCheckoutBtn').addEventListener('click', () => {
        if (cart.length === 0) {
          showToast('Giỏ dự toán đang trống, hãy chọn ít nhất 1 hạng mục.');
          return;
        }
        const summary = cart.map(i => `${i.name} (${i.qty} ${i.unit})`).join('; ');
        closeCartDrawer();
        const noteEl = document.getElementById('qNote');
        noteEl.value = 'Yêu cầu báo giá các hạng mục: ' + summary;
        document.getElementById('form-bao-gia').scrollIntoView({ behavior: 'smooth' });
        showToast('Đã điền danh sách giỏ hàng vào form báo giá. Vui lòng nhập SĐT để gửi!');
      });

      document.getElementById('modalCloseBtn').addEventListener('click', closeDetailModal);
      document.getElementById('detailModal').addEventListener('click', e => {
        if (e.target.id === 'detailModal') closeDetailModal();
      });

      // Gửi Form yêu cầu báo giá trang chủ
      document.getElementById('quoteForm').addEventListener('submit', e => {
        e.preventDefault();
        const name = document.getElementById('qName').value.trim();
        const phone = document.getElementById('qPhone').value.trim();
        if (!name || !phone) {
          showToast('Vui lòng nhập đầy đủ họ tên và số điện thoại.');
          return;
        }
        e.target.reset();
        showToast('Cảm ơn ' + name + '! Cơ Khí DƯƠNG LỄ sẽ gọi lại số ' + phone + ' trong ít phút.');
      });
    });
  </script>
</body>
</html>
