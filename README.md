<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
    <title>Phương Auto - Nội Thất, Đồ Chơi & Độ Xe Ô Tô Chính Hãng Đà Nẵng | phuongauto.com</title>
    <meta name="description" content="Phương Auto - Trung tâm nâng cấp phụ kiện, màn hình Android, camera 360, độ đèn, bọc ghế da, phim cách nhiệt 3M uy tín tại 146 - 148 Lê Hiến Mai, An Khê, Đà Nẵng. Hotline: 0931.903.842">

    <!-- Thumbnail & Open Graph khi chia sẻ đường link website -->
    <meta property="og:type" content="website">
    <meta property="og:site_name" content="Phương Auto - phuongauto.com">
    <meta property="og:title" content="Phương Auto | Nội Thất & Độ Xe Ô Tô Chính Hãng Đà Nẵng">
    <meta property="og:description" content="Màn hình Android, Camera 360, Độ loa, Độ đèn, Bọc ghế da, Phim cách nhiệt 3M tại 146 - 148 Lê Hiến Mai, An Khê, TP Đà Nẵng. Hotline: 0931.903.842">
    <meta property="og:url" content="https://phuongauto.com">
    <meta property="og:image" content="https://drive.google.com/thumbnail?id=12LIZe8kPRG8k15SEvHEpbd45TTN4Lgx7&sz=w1000">
    <meta property="og:image:width" content="1000">
    <meta property="og:image:height" content="1000">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:title" content="Phương Auto - phuongauto.com">
    <meta name="twitter:description" content="Trung tâm phụ kiện & độ xe ô tô chuyên nghiệp tại Đà Nẵng - Hotline: 0931.903.842">
    <meta name="twitter:image" content="https://drive.google.com/thumbnail?id=12LIZe8kPRG8k15SEvHEpbd45TTN4Lgx7&sz=w1000">
    <link rel="icon" type="image/png" href="https://drive.google.com/thumbnail?id=12LIZe8kPRG8k15SEvHEpbd45TTN4Lgx7&sz=w256">

    <!-- Google Fonts: Inter & Roboto (chuẩn Flatsome dễ đọc) -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">

    <!-- Font Awesome 6 Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        brand: {
                            DEFAULT: '#C8102E', /* Đỏ thể thao đồng bộ logo Phương Auto */
                            dark: '#9E0B22',
                            light: '#FEF2F2',
                        },
                        carbon: {
                            DEFAULT: '#161922',
                            light: '#232836',
                        }
                    }
                }
            }
        }
    </script>

    <style>
        /* =========================================================
           CẤU HÌNH CHUNG CHỐNG TRÀN VIỀN & CHUẨN FLATSOME 98%
        ========================================================= */
        *, *::before, *::after {
            box-sizing: border-box;
        }

        html, body {
            margin: 0;
            padding: 0;
            width: 100%;
            max-width: 100%;
            overflow-x: hidden;
            font-family: 'Inter', sans-serif;
            background-color: #F7F8FA;
            color: #1F2937;
            scroll-behavior: smooth;
            -webkit-font-smoothing: antialiased;
        }

        /* Chiều ngang giao diện trên máy tính bằng 98% màn hình, căn giữa tuyệt đối */
        .pa-container {
            width: 100%;
            max-width: 100%;
            margin-left: auto;
            margin-right: auto;
            padding-left: 12px;
            padding-right: 12px;
        }

        @media (min-width: 1024px) {
            .pa-container {
                width: 98%;
                max-width: 98%;
                padding-left: 12px;
                padding-right: 12px;
            }
        }

        /* =========================================================
           HEADER & THANH DANH MỤC (KHÔNG XUỐNG DÒNG TÊN DANH MỤC)
        ========================================================= */
        .desktop-nav-list {
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: center;
            gap: 2px 6px;
            list-style: none;
            margin: 0;
            padding: 0;
        }

        .desktop-nav-item {
            position: relative;
            flex-shrink: 0;
        }

        .desktop-nav-link {
            display: inline-flex;
            align-items: center;
            gap: 4px;
            white-space: nowrap; /* Đảm bảo tên danh mục luôn viết liền 1 dòng, không gãy chữ */
            font-size: 11.5px;
            font-weight: 700;
            text-transform: uppercase;
            letter-spacing: 0.01em;
            color: #FFFFFF;
            padding: 10px 8px;
            transition: background-color 0.2s ease, color 0.2s ease;
            border-radius: 4px;
        }

        @media (min-width: 1360px) {
            .desktop-nav-link {
                font-size: 12px;
                padding: 11px 10px;
            }
            .desktop-nav-list {
                gap: 2px 10px;
            }
        }

        .desktop-nav-link:hover,
        .desktop-nav-item:hover > .desktop-nav-link {
            background-color: rgba(255, 255, 255, 0.14);
            color: #FFFFFF;
        }

        /* Dropdown menu chuẩn Flatsome */
        .desktop-dropdown {
            position: absolute;
            top: 100%;
            left: 0;
            min-width: 245px;
            background: #FFFFFF;
            border: 1px solid #E5E7EB;
            border-top: 3px solid #C8102E;
            border-radius: 0 0 8px 8px;
            box-shadow: 0 12px 28px rgba(0, 0, 0, 0.14);
            opacity: 0;
            visibility: hidden;
            transform: translateY(6px);
            transition: all 0.2s ease;
            z-index: 60;
            padding: 6px 0;
        }

        .desktop-nav-item:hover > .desktop-dropdown {
            opacity: 1;
            visibility: visible;
            transform: translateY(0);
        }

        .desktop-dropdown a {
            display: block;
            padding: 8px 14px;
            font-size: 12.5px;
            font-weight: 500;
            color: #374151;
            white-space: normal;
            transition: all 0.15s ease;
        }

        .desktop-dropdown a:hover {
            background-color: #FEF2F2;
            color: #C8102E;
            padding-left: 18px;
        }

        /* Thanh cuộn danh mục nhanh trên điện thoại */
        .mobile-cat-scroll {
            display: flex;
            overflow-x: auto;
            -webkit-overflow-scrolling: touch;
            scrollbar-width: none;
            gap: 8px;
            padding: 8px 12px;
        }
        .mobile-cat-scroll::-webkit-scrollbar {
            display: none;
        }
        .mobile-cat-pill {
            flex-shrink: 0;
            white-space: nowrap;
            font-size: 12px;
            font-weight: 600;
            padding: 6px 12px;
            border-radius: 9999px;
            background: #F3F4F6;
            color: #1F2937;
            border: 1px solid #E5E7EB;
            transition: all 0.2s;
        }
        .mobile-cat-pill.active,
        .mobile-cat-pill:hover {
            background: #C8102E;
            color: #FFFFFF;
            border-color: #C8102E;
        }

        /* =========================================================
           HERO BANNER SLIDER: 1920x1000 (PC) & 300x250 (MOBILE)
           2 ẢNH BẰNG NHAU, TỰ TRƯỢT 3 GIÂY, CHỮ CÁCH XA VIỀN
        ========================================================= */
        .hero-slider-wrapper {
            position: relative;
            width: 100%;
            margin: 0 auto;
            overflow: hidden;
            border-radius: 10px;
            background-color: #111827;
            /* Mobile: chuẩn tỷ lệ 300 x 250 px */
            aspect-ratio: 300 / 250;
            max-width: 100%;
        }

        @media (min-width: 768px) {
            .hero-slider-wrapper {
                /* Máy tính: chuẩn tỷ lệ 1920 x 1000 px */
                aspect-ratio: 1920 / 1000;
                border-radius: 12px;
            }
        }

        .hero-slides-track {
            display: flex;
            width: 100%;
            height: 100%;
            transition: transform 0.65s cubic-bezier(0.25, 0.8, 0.25, 1);
        }

        .hero-slide {
            position: relative;
            min-width: 100%;
            width: 100%;
            height: 100%;
            overflow: hidden;
            display: flex;
            align-items: center;
        }

        .hero-slide-bg {
            position: absolute;
            inset: 0;
            width: 100%;
            height: 100%;
            object-fit: cover;
            object-position: center;
            z-index: 1;
        }

        .hero-slide-overlay {
            position: absolute;
            inset: 0;
            z-index: 2;
            background: linear-gradient(95deg, rgba(16, 20, 29, 0.92) 0%, rgba(16, 20, 29, 0.76) 58%, rgba(16, 20, 29, 0.45) 100%);
        }

        /* Vùng nội dung chữ bên trong banner: cách xa viền rõ ràng trên cả 300x250 và 1920x1000 */
        .hero-slide-content {
            position: relative;
            z-index: 3;
            width: 100%;
            height: 100%;
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding: 20px 28px; /* Cách xa viền trên điện thoại */
            gap: 12px;
        }

        @media (min-width: 768px) {
            .hero-slide-content {
                padding: 40px 72px; /* Cách xa viền trên máy tính */
                gap: 32px;
            }
        }

        @media (min-width: 1280px) {
            .hero-slide-content {
                padding: 60px 110px; /* Cách xa viền rộng rãi chuẩn 1920x1000 */
            }
        }

        /* =========================================================
           CARD SẢN PHẨM CHUẨN FLATSOME
        ========================================================= */
        .flatsome-card {
            background: #FFFFFF;
            border: 1px solid #EBECEF;
            border-radius: 8px;
            overflow: hidden;
            display: flex;
            flex-direction: column;
            transition: transform 0.2s ease, box-shadow 0.2s ease, border-color 0.2s ease;
            height: 100%;
        }

        .flatsome-card:hover {
            transform: translateY(-3px);
            box-shadow: 0 10px 24px rgba(0, 0, 0, 0.08);
            border-color: #E5C1C7;
        }

        .flatsome-thumb {
            position: relative;
            width: 100%;
            aspect-ratio: 1 / 1;
            background: #F9FAFB;
            overflow: hidden;
        }

        .flatsome-thumb img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.35s ease;
        }

        .flatsome-card:hover .flatsome-thumb img {
            transform: scale(1.04);
        }

        /* Badge % giảm giá chuẩn Flatsome ở góc trái bên trên */
        .flatsome-sale-badge {
            position: absolute;
            top: 8px;
            left: 8px;
            z-index: 5;
            background-color: #C8102E;
            color: #FFFFFF;
            font-size: 11px;
            font-weight: 700;
            line-height: 1;
            min-width: 40px;
            height: 40px;
            border-radius: 9999px;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 2px 8px rgba(200, 16, 46, 0.35);
        }

        @media (max-width: 639px) {
            .flatsome-sale-badge {
                top: 6px;
                left: 6px;
                min-width: 34px;
                height: 34px;
                font-size: 10px;
            }
        }

        /* Tên sản phẩm chữ nhỏ chuẩn theme Flatsome, hiển thị đầy đủ không thiếu chữ, không tràn viền */
        .flatsome-product-title {
            font-size: 12.5px;
            line-height: 1.42;
            font-weight: 600;
            color: #1F2937;
            margin: 0 0 6px 0;
            word-break: break-word;
            overflow-wrap: break-word;
        }

        @media (min-width: 768px) {
            .flatsome-product-title {
                font-size: 13.5px;
            }
        }

        .flatsome-card:hover .flatsome-product-title {
            color: #C8102E;
        }

        /* Tiêu đề danh mục Flatsome gạch chân đỏ */
        .flatsome-section-header {
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: space-between;
            gap: 10px;
            border-bottom: 2px solid #E5E7EB;
            padding-bottom: 10px;
            margin-bottom: 18px;
        }

        .flatsome-section-title {
            position: relative;
            font-size: 16px;
            font-weight: 800;
            text-transform: uppercase;
            color: #161922;
            padding-left: 12px;
            margin: 0;
        }

        .flatsome-section-title::before {
            content: '';
            position: absolute;
            left: 0;
            top: 2px;
            bottom: 2px;
            width: 4px;
            background-color: #C8102E;
            border-radius: 2px;
        }

        @media (min-width: 768px) {
            .flatsome-section-title {
                font-size: 18px;
            }
        }

        /* =========================================================
           NÚT LIÊN HỆ NỔI BẬT (ZALO, FACEBOOK, HOTLINE)
        ========================================================= */
        .floating-contact-dock {
            position: fixed;
            right: 14px;
            bottom: 20px;
            z-index: 80;
            display: flex;
            flex-direction: column;
            gap: 10px;
            align-items: flex-end;
        }

        .floating-btn {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
            height: 46px;
            min-width: 46px;
            border-radius: 9999px;
            color: #FFFFFF;
            font-weight: 700;
            font-size: 13px;
            box-shadow: 0 6px 18px rgba(0, 0, 0, 0.22);
            transition: transform 0.2s ease, box-shadow 0.2s ease;
            text-decoration: none;
            padding: 0 12px;
        }

        .floating-btn:hover {
            transform: translateY(-2px) scale(1.03);
            box-shadow: 0 8px 22px rgba(0, 0, 0, 0.28);
        }

        .floating-btn-zalo {
            background: linear-gradient(135deg, #0068FF, #0052CC);
        }

        .floating-btn-fb {
            background: linear-gradient(135deg, #1877F2, #0C5AC0);
        }

        .floating-btn-phone {
            background: linear-gradient(135deg, #E11D48, #B91C1C);
            animation: pulseRing 2s infinite;
        }

        @keyframes pulseRing {
            0% { box-shadow: 0 0 0 0 rgba(200, 16, 46, 0.55); }
            70% { box-shadow: 0 0 0 12px rgba(200, 16, 46, 0); }
            100% { box-shadow: 0 0 0 0 rgba(200, 16, 46, 0); }
        }

        @media (max-width: 639px) {
            .floating-contact-dock {
                right: 10px;
                bottom: 14px;
                gap: 8px;
            }
            .floating-btn {
                height: 44px;
                width: 44px;
                padding: 0;
            }
            .floating-btn .btn-label {
                display: none;
            }
        }
    </style>
</head>
<body>

    <!-- =========================================================
         HEADER 2 HÀNG CHUẨN FLATSOME
         - Hàng trên: Logo gọn nhỏ, Ô tìm kiếm, Giỏ hàng (KHÔNG có nút gọi ngay)
         - Hàng dưới: Danh mục 1 hàng gọn đẹp không xuống dòng chữ
    ========================================================= -->
    <header id="site-header" class="sticky top-0 z-50 bg-white shadow-sm w-full">
        <!-- Hàng 1: Header Main -->
        <div class="border-b border-gray-100">
            <div class="pa-container py-2.5 flex items-center justify-between gap-3">
                <!-- Nút Menu Mobile + Logo gọn nhỏ -->
                <div class="flex items-center gap-2.5 shrink-0">
                    <button id="open-mobile-menu" type="button" aria-label="Mở danh mục" class="lg:hidden w-10 h-10 rounded-lg border border-gray-200 flex items-center justify-center text-gray-700 hover:bg-gray-50 active:scale-95 transition">
                        <i class="fa-solid fa-bars text-lg"></i>
                    </button>

                    <a href="#trang-chu" class="flex items-center gap-2 shrink-0 group">
                        <img
                            src="https://drive.google.com/thumbnail?id=12LIZe8kPRG8k15SEvHEpbd45TTN4Lgx7&sz=w400"
                            alt="Logo Phương Auto"
                            data-gdrive-id="12LIZe8kPRG8k15SEvHEpbd45TTN4Lgx7"
                            onerror="handleImgError(this, '12LIZe8kPRG8k15SEvHEpbd45TTN4Lgx7', 'PHUONG AUTO')"
                            class="h-9 sm:h-11 w-auto max-w-[115px] sm:max-w-[135px] object-contain rounded"
                        >
                        <div class="hidden sm:flex flex-col leading-tight">
                            <span class="text-sm md:text-base font-extrabold tracking-tight text-carbon group-hover:text-brand transition">PHƯƠNG AUTO</span>
                            <span class="text-[10px] font-medium text-gray-500">phuongauto.com</span>
                        </div>
                    </a>
                </div>

                <!-- Ô Tìm kiếm sản phẩm -->
                <div class="flex-1 max-w-2xl relative">
                    <form id="search-form" class="relative flex items-center w-full">
                        <input
                            id="search-input"
                            type="text"
                            placeholder="Tìm màn hình Android, camera 360, bọc ghế da, phim 3M..."
                            autocomplete="off"
                            class="w-full h-10 pl-3.5 pr-11 text-xs sm:text-sm bg-gray-100 border border-gray-200 rounded-full focus:outline-none focus:bg-white focus:border-brand focus:ring-2 focus:ring-brand/15 transition"
                        >
                        <button type="submit" aria-label="Tìm kiếm" class="absolute right-1 top-1/2 -translate-y-1/2 w-8 h-8 rounded-full bg-brand text-white flex items-center justify-center hover:bg-brand-dark transition">
                            <i class="fa-solid fa-magnifying-glass text-xs"></i>
                        </button>
                    </form>
                    <!-- Kết quả tìm kiếm nhanh -->
                    <div id="search-results-box" class="hidden absolute left-0 right-0 top-full mt-1.5 bg-white border border-gray-200 rounded-xl shadow-xl z-50 max-h-80 overflow-y-auto divide-y divide-gray-100"></div>
                </div>

                <!-- Giỏ hàng (không để nút gọi ngay trên header tránh tràn viền) -->
                <div class="flex items-center shrink-0">
                    <button id="open-cart-btn" type="button" aria-label="Giỏ hàng" class="relative inline-flex items-center gap-2 h-10 px-3 sm:px-4 rounded-full border border-gray-200 bg-white hover:border-brand hover:text-brand text-gray-800 transition">
                        <i class="fa-solid fa-cart-shopping text-base text-brand"></i>
                        <span class="hidden md:inline text-xs font-bold uppercase">Giỏ hàng</span>
                        <span id="cart-count-badge" class="min-w-[20px] h-5 px-1.5 rounded-full bg-brand text-white text-[11px] font-bold flex items-center justify-center">0</span>
                    </button>
                </div>
            </div>
        </div>

        <!-- Hàng 2 (Máy tính): Thanh danh mục viết liền trên 1 hàng, không xuống dòng tên danh mục -->
        <nav class="hidden lg:block bg-carbon w-full border-b-2 border-brand">
            <div class="pa-container">
                <ul class="desktop-nav-list">
                    <li class="desktop-nav-item">
                        <a href="#trang-chu" class="desktop-nav-link">TRANG CHỦ</a>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#gioi-thieu" class="desktop-nav-link">GIỚI THIỆU</a>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#san-pham" class="desktop-nav-link">
                            SẢN PHẨM <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
                        </a>
                        <div class="desktop-dropdown">
                            <a href="#cat-man-hinh" onclick="selectSubcategory('man-hinh', 'all')">Màn hình & Âm thanh</a>
                            <a href="#cat-camera" onclick="selectSubcategory('camera', 'all')">Camera & Thiết bị an toàn</a>
                            <a href="#cat-noi-that" onclick="selectSubcategory('noi-that', 'all')">Nội thất & Tiện nghi trong xe</a>
                            <a href="#cat-do-den" onclick="selectSubcategory('do-den', 'all')">Độ đèn & Ngoại thất</a>
                        </div>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#cat-man-hinh" onclick="selectSubcategory('man-hinh', 'all')" class="desktop-nav-link">
                            Màn hình & Âm thanh <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
                        </a>
                        <div class="desktop-dropdown">
                            <a href="#cat-man-hinh" onclick="selectSubcategory('man-hinh', 'man-hinh-android')">Màn hình Android ô tô (Zestech, OledPro, Gotech, Teyes...)</a>
                            <a href="#cat-man-hinh" onclick="selectSubcategory('man-hinh', 'android-box')">Android Box ô tô</a>
                            <a href="#cat-man-hinh" onclick="selectSubcategory('man-hinh', 'do-loa')">Độ loa & Âm thanh (Loa Sub, loa cánh, amply, cách âm)</a>
                        </div>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#cat-camera" onclick="selectSubcategory('camera', 'all')" class="desktop-nav-link">
                            Camera & Thiết bị an toàn <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
                        </a>
                        <div class="desktop-dropdown">
                            <a href="#cat-camera" onclick="selectSubcategory('camera', 'cam-hanh-trinh')">Camera hành trình (Vietmap, 70mai...)</a>
                            <a href="#cat-camera" onclick="selectSubcategory('camera', 'cam-360')">Camera 360 độ ô tô</a>
                            <a href="#cat-camera" onclick="selectSubcategory('camera', 'tpms')">Cảm biến áp suất lốp (TPMS)</a>
                            <a href="#cat-camera" onclick="selectSubcategory('camera', 'cam-bien-va-cham')">Cảm biến va chạm / Cảnh báo điểm mù</a>
                        </div>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#cat-noi-that" onclick="selectSubcategory('noi-that', 'all')" class="desktop-nav-link">
                            Nội thất & Tiện nghi trong xe <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
                        </a>
                        <div class="desktop-dropdown">
                            <a href="#cat-noi-that" onclick="selectSubcategory('noi-that', 'boc-ghe-da')">Bọc ghế da ô tô (Da Nappa, da công nghiệp, simili)</a>
                            <a href="#cat-noi-that" onclick="selectSubcategory('noi-that', 'tham-lot-san')">Thảm lót sàn (Thảm 360, thảm đúc TPE, thảm 5D/6D)</a>
                            <a href="#cat-noi-that" onclick="selectSubcategory('noi-that', 'tran-sao')">Độ trần sao / Bọc trần da lộn</a>
                            <a href="#cat-noi-that" onclick="selectSubcategory('noi-that', 'cua-hit')">Cửa hít tự động / Cốp điện tự động</a>
                            <a href="#cat-noi-that" onclick="selectSubcategory('noi-that', 'smartkey')">Đề nổ từ xa Smartkey</a>
                        </div>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#cat-do-den" onclick="selectSubcategory('do-den', 'all')" class="desktop-nav-link">
                            Độ đèn & Ngoại thất <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
                        </a>
                        <div class="desktop-dropdown">
                            <a href="#cat-do-den" onclick="selectSubcategory('do-den', 'do-den-tang-sang')">Độ đèn tăng sáng (Bi Laser, Bi LED, Bi gầm)</a>
                            <a href="#cat-do-den" onclick="selectSubcategory('do-den', 'led-noi-that')">Đèn LED nội thất (Ambient Light)</a>
                            <a href="#cat-do-den" onclick="selectSubcategory('do-den', 'phim-cach-nhiet')">Dán phim cách nhiệt (3M, Llumar, Xpel, Ceramax...)</a>
                            <a href="#cat-do-den" onclick="selectSubcategory('do-den', 'phu-kien')">Phụ kiện trang trí (Vè che mưa, bệ bước chân, ốp chống trầy...)</a>
                        </div>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#dich-vu" class="desktop-nav-link">Dịch vụ lắp đặt & Độ xe</a>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#tin-tuc" class="desktop-nav-link">Tin tức</a>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#lien-he" class="desktop-nav-link">Liên hệ</a>
                    </li>
                </ul>
            </div>
        </nav>

        <!-- Hàng 2 (Điện thoại): Thanh danh mục cuộn ngang gọn đẹp -->
        <div class="lg:hidden bg-white border-b border-gray-200">
            <div class="mobile-cat-scroll">
                <a href="#trang-chu" class="mobile-cat-pill active">Trang chủ</a>
                <a href="#gioi-thieu" class="mobile-cat-pill">Giới thiệu</a>
                <a href="#cat-man-hinh" class="mobile-cat-pill">Màn hình & Âm thanh</a>
                <a href="#cat-camera" class="mobile-cat-pill">Camera & An toàn</a>
                <a href="#cat-noi-that" class="mobile-cat-pill">Nội thất & Tiện nghi</a>
                <a href="#cat-do-den" class="mobile-cat-pill">Độ đèn & Ngoại thất</a>
                <a href="#dich-vu" class="mobile-cat-pill">Dịch vụ lắp đặt</a>
                <a href="#tin-tuc" class="mobile-cat-pill">Tin tức</a>
                <a href="#lien-he" class="mobile-cat-pill">Liên hệ</a>
            </div>
        </div>
    </header>

    <!-- =========================================================
         DRAWER MENU ĐIỆN THOẠI (CHUẨN FLATSOME OFF-CANVAS)
    ========================================================= -->
    <div id="mobile-menu-overlay" class="fixed inset-0 bg-black/50 z-[90] hidden transition-opacity"></div>
    <aside id="mobile-menu-drawer" class="fixed top-0 left-0 bottom-0 w-[84%] max-w-[320px] bg-white z-[95] -translate-x-full transition-transform duration-300 flex flex-col shadow-2xl">
        <div class="flex items-center justify-between px-4 py-3 bg-carbon text-white border-b-2 border-brand">
            <div class="flex items-center gap-2">
                <img src="https://drive.google.com/thumbnail?id=12LIZe8kPRG8k15SEvHEpbd45TTN4Lgx7&sz=w300" alt="Phương Auto" onerror="handleImgError(this, '12LIZe8kPRG8k15SEvHEpbd45TTN4Lgx7', 'PA')" class="h-8 w-auto bg-white rounded p-0.5">
                <span class="font-bold text-sm">DANH MỤC PHƯƠNG AUTO</span>
            </div>
            <button id="close-mobile-menu" type="button" aria-label="Đóng menu" class="w-8 h-8 rounded-full bg-white/10 flex items-center justify-center text-white">
                <i class="fa-solid fa-xmark"></i>
            </button>
        </div>
        <div class="flex-1 overflow-y-auto divide-y divide-gray-100 text-sm">
            <a href="#trang-chu" class="mobile-nav-close block px-4 py-3 font-bold text-gray-800 hover:text-brand">TRANG CHỦ</a>
            <a href="#gioi-thieu" class="mobile-nav-close block px-4 py-3 font-bold text-gray-800 hover:text-brand">GIỚI THIỆU</a>

            <!-- Nhóm 1 -->
            <div class="px-4 py-2.5">
                <a href="#cat-man-hinh" class="mobile-nav-close block font-bold text-brand mb-1.5">Màn hình & Âm thanh</a>
                <ul class="space-y-1.5 pl-3 text-xs text-gray-600">
                    <li><a href="#cat-man-hinh" onclick="selectSubcategory('man-hinh', 'man-hinh-android')" class="mobile-nav-close block py-1">• Màn hình Android ô tô (Zestech, OledPro, Gotech, Teyes...)</a></li>
                    <li><a href="#cat-man-hinh" onclick="selectSubcategory('man-hinh', 'android-box')" class="mobile-nav-close block py-1">• Android Box ô tô</a></li>
                    <li><a href="#cat-man-hinh" onclick="selectSubcategory('man-hinh', 'do-loa')" class="mobile-nav-close block py-1">• Độ loa & Âm thanh (Loa Sub, loa cánh, amply, cách âm)</a></li>
                </ul>
            </div>

            <!-- Nhóm 2 -->
            <div class="px-4 py-2.5">
                <a href="#cat-camera" class="mobile-nav-close block font-bold text-brand mb-1.5">Camera & Thiết bị an toàn</a>
                <ul class="space-y-1.5 pl-3 text-xs text-gray-600">
                    <li><a href="#cat-camera" onclick="selectSubcategory('camera', 'cam-hanh-trinh')" class="mobile-nav-close block py-1">• Camera hành trình (Vietmap, 70mai...)</a></li>
                    <li><a href="#cat-camera" onclick="selectSubcategory('camera', 'cam-360')" class="mobile-nav-close block py-1">• Camera 360 độ ô tô</a></li>
                    <li><a href="#cat-camera" onclick="selectSubcategory('camera', 'tpms')" class="mobile-nav-close block py-1">• Cảm biến áp suất lốp (TPMS)</a></li>
                    <li><a href="#cat-camera" onclick="selectSubcategory('camera', 'cam-bien-va-cham')" class="mobile-nav-close block py-1">• Cảm biến va chạm / Cảnh báo điểm mù</a></li>
                </ul>
            </div>

            <!-- Nhóm 3 -->
            <div class="px-4 py-2.5">
                <a href="#cat-noi-that" class="mobile-nav-close block font-bold text-brand mb-1.5">Nội thất & Tiện nghi trong xe</a>
                <ul class="space-y-1.5 pl-3 text-xs text-gray-600">
                    <li><a href="#cat-noi-that" onclick="selectSubcategory('noi-that', 'boc-ghe-da')" class="mobile-nav-close block py-1">• Bọc ghế da ô tô (Da Nappa, da công nghiệp, simili)</a></li>
                    <li><a href="#cat-noi-that" onclick="selectSubcategory('noi-that', 'tham-lot-san')" class="mobile-nav-close block py-1">• Thảm lót sàn (Thảm 360, thảm đúc TPE, thảm 5D/6D)</a></li>
                    <li><a href="#cat-noi-that" onclick="selectSubcategory('noi-that', 'tran-sao')" class="mobile-nav-close block py-1">• Độ trần sao / Bọc trần da lộn</a></li>
                    <li><a href="#cat-noi-that" onclick="selectSubcategory('noi-that', 'cua-hit')" class="mobile-nav-close block py-1">• Cửa hít tự động / Cốp điện tự động</a></li>
                    <li><a href="#cat-noi-that" onclick="selectSubcategory('noi-that', 'smartkey')" class="mobile-nav-close block py-1">• Đề nổ từ xa Smartkey</a></li>
                </ul>
            </div>

            <!-- Nhóm 4 -->
            <div class="px-4 py-2.5">
                <a href="#cat-do-den" class="mobile-nav-close block font-bold text-brand mb-1.5">Độ đèn & Ngoại thất</a>
                <ul class="space-y-1.5 pl-3 text-xs text-gray-600">
                    <li><a href="#cat-do-den" onclick="selectSubcategory('do-den', 'do-den-tang-sang')" class="mobile-nav-close block py-1">• Độ đèn tăng sáng (Bi Laser, Bi LED, Bi gầm)</a></li>
                    <li><a href="#cat-do-den" onclick="selectSubcategory('do-den', 'led-noi-that')" class="mobile-nav-close block py-1">• Đèn LED nội thất (Ambient Light)</a></li>
                    <li><a href="#cat-do-den" onclick="selectSubcategory('do-den', 'phim-cach-nhiet')" class="mobile-nav-close block py-1">• Dán phim cách nhiệt (3M, Llumar, Xpel, Ceramax...)</a></li>
                    <li><a href="#cat-do-den" onclick="selectSubcategory('do-den', 'phu-kien')" class="mobile-nav-close block py-1">• Phụ kiện trang trí (Vè che mưa, bệ bước chân...)</a></li>
                </ul>
            </div>

            <a href="#dich-vu" class="mobile-nav-close block px-4 py-3 font-bold text-gray-800 hover:text-brand">DỊCH VỤ LẮP ĐẶT & ĐỘ XE</a>
            <a href="#tin-tuc" class="mobile-nav-close block px-4 py-3 font-bold text-gray-800 hover:text-brand">TIN TỨC</a>
            <a href="#lien-he" class="mobile-nav-close block px-4 py-3 font-bold text-gray-800 hover:text-brand">LIÊN HỆ & BÁO GIÁ</a>
        </div>
        <div class="p-3 bg-gray-50 border-t border-gray-200 text-xs text-gray-600">
            <p class="font-bold text-carbon">PHƯƠNG AUTO ĐÀ NẴNG</p>
            <p class="mt-0.5">146 - 148 Lê Hiến Mai, An Khê, TP Đà Nẵng</p>
            <p class="mt-0.5 text-brand font-bold">Hotline: 0931.903.842</p>
        </div>
    </aside>

    <!-- =========================================================
         NỘI DUNG CHÍNH WEBSITE (UXBUILDER MODULAR SECTIONS)
    ========================================================= -->
    <main id="trang-chu" class="w-full">

        <!-- SECTION 1: HERO BANNER SLIDER (2 ẢNH TỰ TRƯỢT 3 GIÂY) -->
        <!-- PC: 1920x1000 | Mobile: 300x250 | Chữ cách xa viền, không thiếu chữ -->
        <section class="pt-3 pb-5 md:pt-4 md:pb-8">
            <div class="pa-container">
                <div id="hero-slider" class="hero-slider-wrapper shadow-md">
                    <div id="hero-track" class="hero-slides-track">

                        <!-- BANNER 1 -->
                        <div class="hero-slide">
                            <img
                                src="https://drive.google.com/thumbnail?id=1rEZzyGqLl3WFaA1ZZcL8hGJNi2GnMedI&sz=w1600"
                                alt="Phương Auto - Nâng cấp Màn hình Android, Camera 360, Độ xe Đà Nẵng"
                                onerror="handleImgError(this, '1rEZzyGqLl3WFaA1ZZcL8hGJNi2GnMedI', 'PHUONG AUTO')"
                                class="hero-slide-bg"
                            >
                            <div class="hero-slide-overlay"></div>
                            <div class="hero-slide-content">
                                <div class="max-w-full md:max-w-[60%] text-white">
                                    <p class="text-[10px] sm:text-xs md:text-sm font-semibold uppercase tracking-wider text-red-400 mb-1 md:mb-3">
                                        PHƯƠNG AUTO • ĐÀ NẴNG
                                    </p>
                                    <h1 class="text-base sm:text-xl md:text-4xl lg:text-5xl font-extrabold leading-tight mb-1.5 md:mb-4">
                                        NÂNG CẤP MÀN HÌNH ANDROID & CAMERA 360 CHÍNH HÃNG
                                    </h1>
                                    <p class="text-[11px] sm:text-xs md:text-base text-gray-200 leading-snug md:leading-relaxed mb-3 md:mb-6">
                                        Lắp đặt giắc zin 100% các thương hiệu Zestech, Teyes, OledPro, Gotech, TexPad. Bảo hành điện tử toàn quốc.
                                    </p>
                                    <div class="flex flex-wrap items-center gap-2 md:gap-3">
                                        <a href="#cat-man-hinh" class="inline-flex items-center gap-1.5 px-3.5 py-1.5 md:px-6 md:py-3 rounded-lg bg-brand hover:bg-brand-dark text-white font-bold text-[11px] md:text-sm transition shadow">
                                            Xem sản phẩm <i class="fa-solid fa-arrow-right text-[10px]"></i>
                                        </a>
                                        <a href="#bao-gia" class="inline-flex items-center gap-1.5 px-3.5 py-1.5 md:px-6 md:py-3 rounded-lg bg-white/15 hover:bg-white/25 text-white border border-white/30 font-semibold text-[11px] md:text-sm transition">
                                            Nhận báo giá
                                        </a>
                                    </div>
                                </div>
                                <!-- Hình minh họa sản phẩm nổi bật bên phải trên máy tính -->
                                <div class="hidden md:flex items-center justify-center w-[36%] max-w-[440px]">
                                    <div class="bg-white/10 backdrop-blur-sm p-3 rounded-2xl border border-white/20 shadow-2xl w-full">
                                        <img
                                            src="https://drive.google.com/thumbnail?id=1LzU7l66kXTclnBLUJcEV1PgZ9s0lRwNg&sz=w800"
                                            alt="Màn hình Android Zestech Z100"
                                            onerror="handleImgError(this, '1LzU7l66kXTclnBLUJcEV1PgZ9s0lRwNg', 'Zestech Z100')"
                                            class="w-full aspect-[4/3] object-cover rounded-xl"
                                        >
                                    </div>
                                </div>
                            </div>
                        </div>

                        <!-- BANNER 2 -->
                        <div class="hero-slide">
                            <img
                                src="https://drive.google.com/thumbnail?id=1qItS0ECfAXsfdKy2EU9QS8LLX6yKx_Zq&sz=w1600"
                                alt="Phương Auto - Độ đèn Bi Laser, Bọc ghế da Nappa, Dán phim cách nhiệt 3M"
                                onerror="handleImgError(this, '1qItS0ECfAXsfdKy2EU9QS8LLX6yKx_Zq', 'PHUONG AUTO')"
                                class="hero-slide-bg"
                            >
                            <div class="hero-slide-overlay"></div>
                            <div class="hero-slide-content">
                                <div class="max-w-full md:max-w-[60%] text-white">
                                    <p class="text-[10px] sm:text-xs md:text-sm font-semibold uppercase tracking-wider text-red-400 mb-1 md:mb-3">
                                        146 - 148 LÊ HIẾN MAI, AN KHÊ, ĐÀ NẴNG
                                    </p>
                                    <h2 class="text-base sm:text-xl md:text-4xl lg:text-5xl font-extrabold leading-tight mb-1.5 md:mb-4">
                                        ĐỘ ĐÈN BI LASER, BỌC GHẾ DA NAPPA & PHIM CÁCH NHIỆT 3M
                                    </h2>
                                    <p class="text-[11px] sm:text-xs md:text-base text-gray-200 leading-snug md:leading-relaxed mb-3 md:mb-6">
                                        Độ loa Audison – Rainbow, LED nội thất Ambient Light, Cửa hít Master Door. Thi công chuẩn kỹ thuật, thẩm mỹ cao.
                                    </p>
                                    <div class="flex flex-wrap items-center gap-2 md:gap-3">
                                        <a href="#cat-do-den" class="inline-flex items-center gap-1.5 px-3.5 py-1.5 md:px-6 md:py-3 rounded-lg bg-brand hover:bg-brand-dark text-white font-bold text-[11px] md:text-sm transition shadow">
                                            Khám phá ngay <i class="fa-solid fa-arrow-right text-[10px]"></i>
                                        </a>
                                        <a href="#dich-vu" class="inline-flex items-center gap-1.5 px-3.5 py-1.5 md:px-6 md:py-3 rounded-lg bg-white/15 hover:bg-white/25 text-white border border-white/30 font-semibold text-[11px] md:text-sm transition">
                                            Ảnh thực tế
                                        </a>
                                    </div>
                                </div>
                                <!-- Hình minh họa sản phẩm nổi bật bên phải trên máy tính -->
                                <div class="hidden md:flex items-center justify-center w-[36%] max-w-[440px]">
                                    <div class="bg-white/10 backdrop-blur-sm p-3 rounded-2xl border border-white/20 shadow-2xl w-full">
                                        <img
                                            src="https://drive.google.com/thumbnail?id=1cJXv9u8ruNaqqHia9vMtct-HHPs81cwm&sz=w800"
                                            alt="Đèn bi Laser Mini Xlight F+ Ultra"
                                            onerror="handleImgError(this, '1cJXv9u8ruNaqqHia9vMtct-HHPs81cwm', 'Xlight F+ Ultra')"
                                            class="w-full aspect-[4/3] object-cover rounded-xl"
                                        >
                                    </div>
                                </div>
                            </div>
                        </div>

                    </div>

                    <!-- Nút điều hướng slider trái/phải -->
                    <button id="hero-prev" type="button" aria-label="Banner trước" class="hidden sm:flex absolute left-3 top-1/2 -translate-y-1/2 z-10 w-10 h-10 rounded-full bg-black/40 hover:bg-brand text-white items-center justify-center transition">
                        <i class="fa-solid fa-chevron-left text-sm"></i>
                    </button>
                    <button id="hero-next" type="button" aria-label="Banner tiếp theo" class="hidden sm:flex absolute right-3 top-1/2 -translate-y-1/2 z-10 w-10 h-10 rounded-full bg-black/40 hover:bg-brand text-white items-center justify-center transition">
                        <i class="fa-solid fa-chevron-right text-sm"></i>
                    </button>

                    <!-- Chấm chỉ báo 2 slide -->
                    <div class="absolute bottom-2.5 md:bottom-4 left-1/2 -translate-x-1/2 z-10 flex items-center gap-2">
                        <button type="button" data-slide="0" aria-label="Slide 1" class="hero-dot w-6 h-2 rounded-full bg-brand transition-all"></button>
                        <button type="button" data-slide="1" aria-label="Slide 2" class="hero-dot w-2.5 h-2 rounded-full bg-white/60 transition-all"></button>
                    </div>
                </div>
            </div>
        </section>

        <!-- SECTION 2: GIỚI THIỆU & HÌNH ẢNH CỬA HÀNG PHƯƠNG AUTO -->
        <section id="gioi-thieu" class="py-6 md:py-8 bg-white border-y border-gray-100">
            <div class="pa-container">
                <div class="flatsome-section-header">
                    <h2 class="flatsome-section-title">Giới thiệu Phương Auto Đà Nẵng</h2>
                    <span class="text-xs text-gray-500 font-medium">146 - 148 Lê Hiến Mai, Phường An Khê, TP Đà Nẵng</span>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
                    <!-- Nội dung giới thiệu -->
                    <div class="lg:col-span-5 space-y-3.5 text-sm text-gray-600 leading-relaxed">
                        <p class="text-base font-bold text-carbon">
                            CÔNG TY TNHH TM&DV PHƯƠNG AUTO – Trung tâm nâng cấp phụ kiện & chăm sóc ô tô chuyên nghiệp tại Đà Nẵng.
                        </p>
                        <p>
                            Với không gian xưởng rộng rãi tại mặt tiền <strong>146 - 148 Lê Hiến Mai, Phường An Khê, TP Đà Nẵng</strong> cùng đội ngũ kỹ thuật viên giàu kinh nghiệm, Phương Auto chuyên phân phối và lắp đặt chính hãng màn hình Android, Android Box, âm thanh ô tô, camera 360, độ đèn tăng sáng, bọc ghế da Nappa, phim cách nhiệt 3M và đồ chơi xe hơi cao cấp.
                        </p>
                        <div class="grid grid-cols-2 gap-3 pt-1">
                            <div class="p-3 rounded-lg bg-gray-50 border border-gray-100">
                                <p class="text-xs font-bold text-brand uppercase">Hàng chính hãng</p>
                                <p class="text-xs text-gray-600 mt-0.5">Bảo hành điện tử minh bạch, giá niêm yết rõ ràng.</p>
                            </div>
                            <div class="p-3 rounded-lg bg-gray-50 border border-gray-100">
                                <p class="text-xs font-bold text-brand uppercase">Lắp đặt chuẩn zin</p>
                                <p class="text-xs text-gray-600 mt-0.5">Cắm giắc zin an toàn, không cắt nối dây điện xe.</p>
                            </div>
                        </div>
                    </div>

                    <!-- 4 Ảnh thực tế cửa hàng Phương Auto -->
                    <div class="lg:col-span-7 grid grid-cols-2 sm:grid-cols-4 lg:grid-cols-2 gap-3">
                        <div class="overflow-hidden rounded-lg border border-gray-200 bg-gray-100 aspect-[16/10] cursor-pointer" onclick="openLightbox('1rEZzyGqLl3WFaA1ZZcL8hGJNi2GnMedI', 'Showroom & Xưởng dịch vụ Phương Auto - 146-148 Lê Hiến Mai')">
                            <img src="https://drive.google.com/thumbnail?id=1rEZzyGqLl3WFaA1ZZcL8hGJNi2GnMedI&sz=w800" alt="Cửa hàng Phương Auto 1" onerror="handleImgError(this, '1rEZzyGqLl3WFaA1ZZcL8hGJNi2GnMedI', 'Cua hang 1')" class="w-full h-full object-cover hover:scale-105 transition duration-300">
                        </div>
                        <div class="overflow-hidden rounded-lg border border-gray-200 bg-gray-100 aspect-[16/10] cursor-pointer" onclick="openLightbox('1qItS0ECfAXsfdKy2EU9QS8LLX6yKx_Zq', 'Không gian thi công chuyên nghiệp tại Phương Auto')">
                            <img src="https://drive.google.com/thumbnail?id=1qItS0ECfAXsfdKy2EU9QS8LLX6yKx_Zq&sz=w800" alt="Cửa hàng Phương Auto 2" onerror="handleImgError(this, '1qItS0ECfAXsfdKy2EU9QS8LLX6yKx_Zq', 'Cua hang 2')" class="w-full h-full object-cover hover:scale-105 transition duration-300">
                        </div>
                        <div class="overflow-hidden rounded-lg border border-gray-200 bg-gray-100 aspect-[16/10] cursor-pointer" onclick="openLightbox('1qCmITBztCljSd01fEUg7iI0REDte-_Mk', 'Khu vực trưng bày phụ kiện ô tô Phương Auto')">
                            <img src="https://drive.google.com/thumbnail?id=1qCmITBztCljSd01fEUg7iI0REDte-_Mk&sz=w800" alt="Cửa hàng Phương Auto 3" onerror="handleImgError(this, '1qCmITBztCljSd01fEUg7iI0REDte-_Mk', 'Cua hang 3')" class="w-full h-full object-cover hover:scale-105 transition duration-300">
                        </div>
                        <div class="overflow-hidden rounded-lg border border-gray-200 bg-gray-100 aspect-[16/10] cursor-pointer" onclick="openLightbox('1E--HfIU80Gy2qAth6mKeGn1_IdIRycHe', 'Đội ngũ kỹ thuật Phương Auto Đà Nẵng')">
                            <img src="https://drive.google.com/thumbnail?id=1E--HfIU80Gy2qAth6mKeGn1_IdIRycHe&sz=w800" alt="Cửa hàng Phương Auto 4" onerror="handleImgError(this, '1E--HfIU80Gy2qAth6mKeGn1_IdIRycHe', 'Cua hang 4')" class="w-full h-full object-cover hover:scale-105 transition duration-300">
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- =========================================================
             SECTION 3: DANH MỤC SẢN PHẨM (CHIA 2 CỘT TRÊN MOBILE)
             Bố cục Flatsome đơn giản, giá & % giảm giá góc trái trên
        ========================================================= -->
        <div id="san-pham" class="py-6 md:py-8 space-y-8 md:space-y-10">

            <!-- NHÓM 1: MÀN HÌNH & ÂM THANH -->
            <section id="cat-man-hinh" class="scroll-mt-32">
                <div class="pa-container">
                    <div class="flatsome-section-header">
                        <h2 class="flatsome-section-title">Màn hình & Âm thanh</h2>
                        <div class="flex flex-wrap gap-1.5" data-filter-group="man-hinh">
                            <button type="button" onclick="selectSubcategory('man-hinh', 'all')" data-sub="all" class="sub-tab-btn px-2.5 py-1 rounded text-xs font-semibold bg-brand text-white transition">Tất cả</button>
                            <button type="button" onclick="selectSubcategory('man-hinh', 'man-hinh-android')" data-sub="man-hinh-android" class="sub-tab-btn px-2.5 py-1 rounded text-xs font-semibold bg-white border border-gray-200 text-gray-700 hover:border-brand hover:text-brand transition">Màn hình Android</button>
                            <button type="button" onclick="selectSubcategory('man-hinh', 'android-box')" data-sub="android-box" class="sub-tab-btn px-2.5 py-1 rounded text-xs font-semibold bg-white border border-gray-200 text-gray-700 hover:border-brand hover:text-brand transition">Android Box</button>
                            <button type="button" onclick="selectSubcategory('man-hinh', 'do-loa')" data-sub="do-loa" class="sub-tab-btn px-2.5 py-1 rounded text-xs font-semibold bg-white border border-gray-200 text-gray-700 hover:border-brand hover:text-brand transition">Độ loa & Âm thanh</button>
                        </div>
                    </div>
                    <div id="grid-man-hinh" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 xl:grid-cols-5 gap-3 md:gap-4"></div>
                </div>
            </section>

            <!-- NHÓM 2: CAMERA & THIẾT BỊ AN TOÀN -->
            <section id="cat-camera" class="scroll-mt-32">
                <div class="pa-container">
                    <div class="flatsome-section-header">
                        <h2 class="flatsome-section-title">Camera & Thiết bị an toàn</h2>
                        <div class="flex flex-wrap gap-1.5" data-filter-group="camera">
                            <button type="button" onclick="selectSubcategory('camera', 'all')" data-sub="all" class="sub-tab-btn px-2.5 py-1 rounded text-xs font-semibold bg-brand text-white transition">Tất cả</button>
                            <button type="button" onclick="selectSubcategory('camera', 'cam-hanh-trinh')" data-sub="cam-hanh-trinh" class="sub-tab-btn px-2.5 py-1 rounded text-xs font-semibold bg-white border border-gray-200 text-gray-700 hover:border-brand hover:text-brand transition">Camera hành trình</button>
                            <button type="button" onclick="selectSubcategory('camera', 'cam-360')" data-sub="cam-360" class="sub-tab-btn px-2.5 py-1 rounded text-xs font-semibold bg-white border border-gray-200 text-gray-700 hover:border-brand hover:text-brand transition">Camera 360 độ</button>
                            <button type="button" onclick="selectSubcategory('camera', 'tpms')" data-sub="tpms" class="sub-tab-btn px-2.5 py-1 rounded text-xs font-semibold bg-white border border-gray-200 text-gray-700 hover:border-brand hover:text-brand transition">Áp suất lốp TPMS</button>
                            <button type="button" onclick="selectSubcategory('camera', 'cam-bien-va-cham')" data-sub="cam-bien-va-cham" class="sub-tab-btn px-2.5 py-1 rounded text-xs font-semibold bg-white border border-gray-200 text-gray-700 hover:border-brand hover:text-brand transition">Cảm biến va chạm</button>
                        </div>
                    </div>
                    <div id="grid-camera" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 xl:grid-cols-5 gap-3 md:gap-4"></div>
                </div>
            </section>

            <!-- NHÓM 3: NỘI THẤT & TIỆN NGHI TRONG XE -->
            <section id="cat-noi-that" class="scroll-mt-32">
                <div class="pa-container">
                    <div class="flatsome-section-header">
                        <h2 class="flatsome-section-title">Nội thất & Tiện nghi trong xe</h2>
                        <div class="flex flex-wrap gap-1.5" data-filter-group="noi-that">
                            <button type="button" onclick="selectSubcategory('noi-that', 'all')" data-sub="all" class="sub-tab-btn px-2.5 py-1 rounded text-xs font-semibold bg-brand text-white transition">Tất cả</button>
                            <button type="button" onclick="selectSubcategory('noi-that', 'boc-ghe-da')" data-sub="boc-ghe-da" class="sub-tab-btn px-2.5 py-1 rounded text-xs font-semibold bg-white border border-gray-200 text-gray-700 hover:border-brand hover:text-brand transition">Bọc ghế da</button>
                            <button type="button" onclick="selectSubcategory('noi-that', 'tham-lot-san')" data-sub="tham-lot-san" class="sub-tab-btn px-2.5 py-1 rounded text-xs font-semibold bg-white border border-gray-200 text-gray-700 hover:border-brand hover:text-brand transition">Thảm lót sàn</button>
                            <button type="button" onclick="selectSubcategory('noi-that', 'tran-sao')" data-sub="tran-sao" class="sub-tab-btn px-2.5 py-1 rounded text-xs font-semibold bg-white border border-gray-200 text-gray-700 hover:border-brand hover:text-brand transition">Độ trần sao</button>
                            <button type="button" onclick="selectSubcategory('noi-that', 'cua-hit')" data-sub="cua-hit" class="sub-tab-btn px-2.5 py-1 rounded text-xs font-semibold bg-white border border-gray-200 text-gray-700 hover:border-brand hover:text-brand transition">Cửa hít / Cốp điện</button>
                            <button type="button" onclick="selectSubcategory('noi-that', 'smartkey')" data-sub="smartkey" class="sub-tab-btn px-2.5 py-1 rounded text-xs font-semibold bg-white border border-gray-200 text-gray-700 hover:border-brand hover:text-brand transition">Smartkey</button>
                        </div>
                    </div>
                    <div id="grid-noi-that" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 xl:grid-cols-5 gap-3 md:gap-4"></div>
                </div>
            </section>

            <!-- NHÓM 4: ĐỘ ĐÈN & NGOẠI THẤT -->
            <section id="cat-do-den" class="scroll-mt-32">
                <div class="pa-container">
                    <div class="flatsome-section-header">
                        <h2 class="flatsome-section-title">Độ đèn & Ngoại thất</h2>
                        <div class="flex flex-wrap gap-1.5" data-filter-group="do-den">
                            <button type="button" onclick="selectSubcategory('do-den', 'all')" data-sub="all" class="sub-tab-btn px-2.5 py-1 rounded text-xs font-semibold bg-brand text-white transition">Tất cả</button>
                            <button type="button" onclick="selectSubcategory('do-den', 'do-den-tang-sang')" data-sub="do-den-tang-sang" class="sub-tab-btn px-2.5 py-1 rounded text-xs font-semibold bg-white border border-gray-200 text-gray-700 hover:border-brand hover:text-brand transition">Độ đèn tăng sáng</button>
                            <button type="button" onclick="selectSubcategory('do-den', 'led-noi-that')" data-sub="led-noi-that" class="sub-tab-btn px-2.5 py-1 rounded text-xs font-semibold bg-white border border-gray-200 text-gray-700 hover:border-brand hover:text-brand transition">LED nội thất</button>
                            <button type="button" onclick="selectSubcategory('do-den', 'phim-cach-nhiet')" data-sub="phim-cach-nhiet" class="sub-tab-btn px-2.5 py-1 rounded text-xs font-semibold bg-white border border-gray-200 text-gray-700 hover:border-brand hover:text-brand transition">Phim cách nhiệt</button>
                            <button type="button" onclick="selectSubcategory('do-den', 'phu-kien')" data-sub="phu-kien" class="sub-tab-btn px-2.5 py-1 rounded text-xs font-semibold bg-white border border-gray-200 text-gray-700 hover:border-brand hover:text-brand transition">Phụ kiện trang trí</button>
                        </div>
                    </div>
                    <div id="grid-do-den" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 xl:grid-cols-5 gap-3 md:gap-4"></div>
                </div>
            </section>
        </div>

        <!-- SECTION 4: DỊCH VỤ LẮP ĐẶT & ĐỘ XE + ẢNH THỰC TẾ THI CÔNG -->
        <section id="dich-vu" class="py-8 bg-white border-y border-gray-100 scroll-mt-28">
            <div class="pa-container">
                <div class="flatsome-section-header">
                    <h2 class="flatsome-section-title">Dịch vụ lắp đặt & Độ xe chuyên nghiệp</h2>
                    <a href="#bao-gia" class="text-xs font-bold text-brand hover:underline">Đặt lịch lắp đặt →</a>
                </div>

                <!-- Khối dịch vụ chính -->
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center mb-8">
                    <div class="lg:col-span-5 overflow-hidden rounded-xl border border-gray-200 shadow-sm cursor-pointer" onclick="openLightbox('14brMmXnyYxL__j_eKB6ISLpzq8jbh7Hz', 'Dịch vụ lắp đặt & Độ xe chuyên nghiệp tại Phương Auto')">
                        <img
                            src="https://drive.google.com/thumbnail?id=14brMmXnyYxL__j_eKB6ISLpzq8jbh7Hz&sz=w1000"
                            alt="Dịch vụ lắp đặt & Độ xe Phương Auto"
                            onerror="handleImgError(this, '14brMmXnyYxL__j_eKB6ISLpzq8jbh7Hz', 'Dich vu do xe')"
                            class="w-full aspect-[16/10] object-cover hover:scale-105 transition duration-300"
                        >
                    </div>
                    <div class="lg:col-span-7">
                        <h3 class="text-lg font-extrabold text-carbon mb-2">Thi công trọn gói – Chuẩn kỹ thuật – Bảo hành dài lâu</h3>
                        <p class="text-sm text-gray-600 leading-relaxed mb-4">
                            Phương Auto nhận tư vấn và thi công nâng cấp toàn diện từ A–Z cho tất cả các dòng xe phổ thông đến xe sang (VinFast, Toyota, Mazda, Hyundai, Kia, Ford, Honda, Mitsubishi, Mercedes...). Mọi hạng mục điện, âm thanh, ánh sáng đều sử dụng giắc chuyển chuyên dụng theo xe.
                        </p>
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5 text-xs sm:text-sm text-gray-700 mb-5">
                            <div class="flex items-center gap-2"><i class="fa-solid fa-check text-brand"></i> Lắp đặt màn hình Android, Android Box, Camera 360</div>
                            <div class="flex items-center gap-2"><i class="fa-solid fa-check text-brand"></i> Nâng cấp âm thanh loa Sub, loa cánh, cách âm chống ồn</div>
                            <div class="flex items-center gap-2"><i class="fa-solid fa-check text-brand"></i> Độ đèn Bi Laser, Bi LED, Bi gầm, LED nội thất Ambient</div>
                            <div class="flex items-center gap-2"><i class="fa-solid fa-check text-brand"></i> Bọc ghế da Nappa, trần sao rơi, thảm sàn TPE, dán phim 3M</div>
                        </div>
                        <a href="#bao-gia" class="inline-flex items-center gap-2 px-5 py-2.5 rounded-lg bg-brand hover:bg-brand-dark text-white text-xs sm:text-sm font-bold transition">
                            <i class="fa-regular fa-calendar-check"></i> Đăng ký lịch lắp đặt & báo giá
                        </a>
                    </div>
                </div>

                <!-- 10 Hình ảnh thi công thực tế -->
                <div>
                    <h3 class="text-sm md:text-base font-bold text-carbon uppercase mb-3 flex items-center gap-2">
                        <span class="w-2 h-2 rounded-full bg-brand"></span> Hình ảnh thi công thực tế tại Phương Auto
                    </h3>
                    <div id="real-gallery-grid" class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-5 gap-2.5 md:gap-3"></div>
                </div>
            </div>
        </section>

        <!-- SECTION 5: DANH MỤC CÁC BÀI VIẾT / TIN TỨC TRANG CHỦ -->
        <section id="tin-tuc" class="py-8 scroll-mt-28">
            <div class="pa-container">
                <div class="flatsome-section-header">
                    <h2 class="flatsome-section-title">Tin tức & Kinh nghiệm nâng cấp xe</h2>
                    <div class="flex flex-wrap gap-1.5" id="blog-filter-tabs">
                        <button type="button" onclick="filterPosts('all')" data-post-cat="all" class="post-tab-btn px-2.5 py-1 rounded text-xs font-semibold bg-brand text-white transition">Tất cả bài viết</button>
                        <button type="button" onclick="filterPosts('tu-van')" data-post-cat="tu-van" class="post-tab-btn px-2.5 py-1 rounded text-xs font-semibold bg-white border border-gray-200 text-gray-700 hover:border-brand transition">Tư vấn sản phẩm</button>
                        <button type="button" onclick="filterPosts('kinh-nghiem')" data-post-cat="kinh-nghiem" class="post-tab-btn px-2.5 py-1 rounded text-xs font-semibold bg-white border border-gray-200 text-gray-700 hover:border-brand transition">Kinh nghiệm chăm sóc xe</button>
                    </div>
                </div>

                <div id="blog-posts-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4"></div>
            </div>
        </section>

        <!-- SECTION 6: FORM YÊU CẦU BÁO GIÁ + GOOGLE MAP + FANPAGE FACEBOOK -->
        <section id="lien-he" class="py-8 bg-white border-t border-gray-200 scroll-mt-28">
            <div class="pa-container">
                <div class="flatsome-section-header">
                    <h2 class="flatsome-section-title">Yêu cầu báo giá & Kết nối Phương Auto</h2>
                    <span class="text-xs font-semibold text-brand">Hotline tư vấn: 0931.903.842</span>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
                    <!-- CỘT 1: FORM YÊU CẦU & BÁO GIÁ TRANG CHỦ -->
                    <div id="bao-gia" class="lg:col-span-5 bg-gray-50 border border-gray-200 rounded-xl p-5 scroll-mt-28">
                        <h3 class="text-base font-extrabold text-carbon uppercase mb-1">Gửi yêu cầu & Nhận báo giá nhanh</h3>
                        <p class="text-xs text-gray-500 mb-4">Để lại dòng xe và hạng mục cần nâng cấp, kỹ thuật viên Phương Auto sẽ liên hệ báo giá chi tiết trong 15 phút.</p>

                        <form id="quote-form" class="space-y-3">
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                                <div>
                                    <label for="q-name" class="block text-xs font-semibold text-gray-700 mb-1">Họ và tên *</label>
                                    <input id="q-name" type="text" required placeholder="Nhập họ tên của bạn" class="w-full px-3 py-2 text-sm bg-white border border-gray-300 rounded-lg focus:outline-none focus:border-brand">
                                </div>
                                <div>
                                    <label for="q-phone" class="block text-xs font-semibold text-gray-700 mb-1">Số điện thoại / Zalo *</label>
                                    <input id="q-phone" type="tel" required placeholder="VD: 0931.xxx.xxx" class="w-full px-3 py-2 text-sm bg-white border border-gray-300 rounded-lg focus:outline-none focus:border-brand">
                                </div>
                            </div>

                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                                <div>
                                    <label for="q-car" class="block text-xs font-semibold text-gray-700 mb-1">Dòng xe & Đời xe</label>
                                    <input id="q-car" type="text" placeholder="VD: Mazda CX-5 2024, VF5..." class="w-full px-3 py-2 text-sm bg-white border border-gray-300 rounded-lg focus:outline-none focus:border-brand">
                                </div>
                                <div>
                                    <label for="q-service" class="block text-xs font-semibold text-gray-700 mb-1">Danh mục quan tâm</label>
                                    <select id="q-service" class="w-full px-3 py-2 text-sm bg-white border border-gray-300 rounded-lg focus:outline-none focus:border-brand">
                                        <option value="Màn hình Android & Âm thanh">Màn hình Android & Âm thanh</option>
                                        <option value="Camera 360 & Thiết bị an toàn">Camera 360 & Thiết bị an toàn</option>
                                        <option value="Bọc ghế da, Thảm sàn, Nội thất">Bọc ghế da, Thảm sàn, Nội thất</option>
                                        <option value="Độ đèn Bi Laser, LED, Phim 3M">Độ đèn Bi Laser, LED, Phim 3M</option>
                                        <option value="Tư vấn combo độ xe trọn gói">Tư vấn combo độ xe trọn gói</option>
                                    </select>
                                </div>
                            </div>

                            <div>
                                <label for="q-note" class="block text-xs font-semibold text-gray-700 mb-1">Nội dung yêu cầu chi tiết</label>
                                <textarea id="q-note" rows="3" placeholder="Ghi rõ sản phẩm muốn báo giá hoặc thời gian dự kiến ghé xưởng..." class="w-full px-3 py-2 text-sm bg-white border border-gray-300 rounded-lg focus:outline-none focus:border-brand"></textarea>
                            </div>

                            <button type="submit" class="w-full py-2.5 px-4 rounded-lg bg-brand hover:bg-brand-dark text-white font-bold text-sm transition shadow-sm">
                                <i class="fa-solid fa-paper-plane mr-1.5"></i> GỬI YÊU CẦU BÁO GIÁ
                            </button>

                            <!-- Thông báo kết quả gửi form (thay thế hoàn toàn alert) -->
                            <div id="quote-feedback" class="hidden p-3 rounded-lg bg-green-50 border border-green-200 text-green-800 text-xs font-medium"></div>
                        </form>
                    </div>

                    <!-- CỘT 2: BẢN ĐỒ GOOGLE MAP RA NGOÀI TRANG CHỦ -->
                    <div class="lg:col-span-4 flex flex-col bg-gray-50 border border-gray-200 rounded-xl overflow-hidden">
                        <div class="px-4 py-3 bg-carbon text-white flex items-center justify-between">
                            <span class="text-xs font-bold uppercase"><i class="fa-solid fa-location-dot text-brand mr-1.5"></i> Bản đồ Google Map</span>
                            <a href="https://www.google.com/maps/search/?api=1&query=146+Le+Hien+Mai,+An+Khe,+Da+Nang" target="_blank" rel="noopener noreferrer" class="text-[11px] text-red-300 hover:text-white underline">Mở chỉ đường</a>
                        </div>
                        <div class="flex-1 min-h-[290px] w-full bg-gray-200 relative">
                            <iframe
                                title="Bản đồ Phương Auto 146 - 148 Lê Hiến Mai, An Khê, Đà Nẵng"
                                src="https://maps.google.com/maps?q=146%20L%C3%AA%20Hi%E1%BA%BFn%20Mai,%20An%20Kh%C3%AA,%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
                                class="w-full h-full min-h-[290px] border-0"
                                loading="lazy"
                                referrerpolicy="no-referrer-when-downgrade"
                            ></iframe>
                        </div>
                        <div class="p-3 text-xs text-gray-700 bg-white border-t border-gray-200">
                            <p class="font-bold text-carbon">CÔNG TY TNHH TM&DV PHƯƠNG AUTO</p>
                            <p class="text-gray-600 mt-0.5">146 - 148 Lê Hiến Mai, Phường An Khê, TP Đà Nẵng</p>
                            <p class="text-gray-600 mt-0.5">Mở cửa: 07:30 – 18:00 (Thứ 2 – Chủ Nhật)</p>
                        </div>
                    </div>

                    <!-- CỘT 3: FANPAGE FACEBOOK PHƯƠNG AUTO RA NGOÀI TRANG CHỦ -->
                    <div class="lg:col-span-3 flex flex-col bg-gray-50 border border-gray-200 rounded-xl overflow-hidden">
                        <div class="px-4 py-3 bg-[#1877F2] text-white flex items-center justify-between">
                            <span class="text-xs font-bold uppercase"><i class="fa-brands fa-facebook mr-1.5"></i> Fanpage Facebook</span>
                            <a href="https://www.facebook.com/phuong75auto?locale=vi_VN" target="_blank" rel="noopener noreferrer" class="text-[11px] text-white/90 hover:text-white underline">Xem trang</a>
                        </div>

                        <!-- Card giới thiệu Fanpage + Nhúng Facebook Page Plugin -->
                        <div class="p-3 bg-white border-b border-gray-200">
                            <div class="flex items-center gap-2.5">
                                <img src="https://drive.google.com/thumbnail?id=12LIZe8kPRG8k15SEvHEpbd45TTN4Lgx7&sz=w200" alt="Phương Auto Facebook" onerror="handleImgError(this, '12LIZe8kPRG8k15SEvHEpbd45TTN4Lgx7', 'PA')" class="w-11 h-11 rounded-full object-contain border border-gray-200 p-0.5 bg-white shrink-0">
                                <div class="min-w-0">
                                    <a href="https://www.facebook.com/phuong75auto?locale=vi_VN" target="_blank" rel="noopener noreferrer" class="font-bold text-sm text-carbon hover:text-[#1877F2] block truncate">Phương Auto - Đà Nẵng</a>
                                    <p class="text-[11px] text-gray-500">fb.com/phuong75auto</p>
                                </div>
                            </div>
                            <a href="https://www.facebook.com/phuong75auto?locale=vi_VN" target="_blank" rel="noopener noreferrer" class="mt-2.5 w-full inline-flex items-center justify-center gap-1.5 py-1.5 px-3 rounded-lg bg-[#1877F2] hover:bg-[#1465D1] text-white text-xs font-bold transition">
                                <i class="fa-brands fa-facebook-f"></i> Theo dõi Fanpage Phương Auto
                            </a>
                        </div>

                        <!-- Nhúng Facebook Page Plugin trực tiếp -->
                        <div class="flex-1 w-full bg-white flex items-center justify-center overflow-hidden min-h-[220px]">
                            <iframe
                                title="Fanpage Facebook Phương Auto"
                                src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fphuong75auto&tabs=timeline&width=340&height=250&small_header=true&adapt_container_width=true&hide_cover=false&show_facepile=true"
                                width="100%"
                                height="250"
                                style="border:none;overflow:hidden;width:100%;"
                                scrolling="no"
                                frameborder="0"
                                allowfullscreen="true"
                                allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share"
                                loading="lazy"
                            ></iframe>
                        </div>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <!-- =========================================================
         FOOTER CHUẨN FLATSOME
    ========================================================= -->
    <footer class="bg-carbon text-gray-300 border-t-4 border-brand">
        <div class="pa-container py-9">
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-7 text-xs sm:text-sm">
                <!-- Cột 1: Thông tin doanh nghiệp -->
                <div>
                    <div class="flex items-center gap-2.5 mb-3">
                        <img src="https://drive.google.com/thumbnail?id=12LIZe8kPRG8k15SEvHEpbd45TTN4Lgx7&sz=w300" alt="Phương Auto Logo" onerror="handleImgError(this, '12LIZe8kPRG8k15SEvHEpbd45TTN4Lgx7', 'PA')" class="h-10 w-auto bg-white rounded p-1">
                        <div>
                            <p class="font-extrabold text-white text-sm">PHƯƠNG AUTO</p>
                            <p class="text-[11px] text-gray-400">phuongauto.com</p>
                        </div>
                    </div>
                    <p class="text-xs text-gray-400 leading-relaxed mb-3">
                        CÔNG TY TNHH TM&DV PHƯƠNG AUTO – Chuyên phân phối, lắp đặt phụ kiện, đồ chơi ô tô chính hãng & nâng cấp xe chuyên nghiệp tại Đà Nẵng.
                    </p>
                    <ul class="space-y-1.5 text-xs">
                        <li class="flex items-start gap-2"><i class="fa-solid fa-location-dot text-brand mt-0.5"></i><span>146 - 148 Lê Hiến Mai, Phường An Khê, TP Đà Nẵng</span></li>
                        <li class="flex items-center gap-2"><i class="fa-solid fa-phone text-brand"></i><a href="tel:0931903842" class="hover:text-white font-bold">0931.903.842</a></li>
                        <li class="flex items-center gap-2"><i class="fa-solid fa-globe text-brand"></i><span>phuongauto.com</span></li>
                        <li class="flex items-center gap-2"><i class="fa-regular fa-clock text-brand"></i><span>07:30 – 18:00 (Thứ 2 – Chủ Nhật)</span></li>
                    </ul>
                </div>

                <!-- Cột 2: Danh mục sản phẩm -->
                <div>
                    <h4 class="text-white font-bold uppercase text-xs tracking-wider mb-3 pb-1.5 border-b border-white/10">Danh mục sản phẩm</h4>
                    <ul class="space-y-2 text-xs">
                        <li><a href="#cat-man-hinh" class="hover:text-white transition">Màn hình Android ô tô (Zestech, OledPro, Gotech, Teyes)</a></li>
                        <li><a href="#cat-man-hinh" class="hover:text-white transition">Android Box & Độ loa âm thanh ô tô</a></li>
                        <li><a href="#cat-camera" class="hover:text-white transition">Camera hành trình & Camera 360 độ</a></li>
                        <li><a href="#cat-camera" class="hover:text-white transition">Cảm biến áp suất lốp TPMS & Cảm biến lùi</a></li>
                        <li><a href="#cat-noi-that" class="hover:text-white transition">Bọc ghế da Nappa, Thảm sàn, Trần sao, Cửa hít</a></li>
                        <li><a href="#cat-do-den" class="hover:text-white transition">Độ đèn Bi Laser, LED nội thất & Phim cách nhiệt 3M</a></li>
                    </ul>
                </div>

                <!-- Cột 3: Hỗ trợ khách hàng -->
                <div>
                    <h4 class="text-white font-bold uppercase text-xs tracking-wider mb-3 pb-1.5 border-b border-white/10">Hỗ trợ & Chính sách</h4>
                    <ul class="space-y-2 text-xs">
                        <li><a href="#dich-vu" class="hover:text-white transition">Quy trình lắp đặt chuẩn giắc zin 100%</a></li>
                        <li><a href="#bao-gia" class="hover:text-white transition">Chính sách bảo hành điện tử chính hãng</a></li>
                        <li><a href="#bao-gia" class="hover:text-white transition">Tư vấn nâng cấp theo từng dòng xe</a></li>
                        <li><a href="#tin-tuc" class="hover:text-white transition">Kiến thức & Kinh nghiệm chăm sóc xe</a></li>
                        <li><a href="#lien-he" class="hover:text-white transition">Liên hệ đặt lịch thi công tại xưởng</a></li>
                    </ul>
                </div>

                <!-- Cột 4: Kết nối nhanh -->
                <div>
                    <h4 class="text-white font-bold uppercase text-xs tracking-wider mb-3 pb-1.5 border-b border-white/10">Kết nối với Phương Auto</h4>
                    <p class="text-xs text-gray-400 mb-3">Theo dõi các dự án thi công thực tế mới nhất và chương trình ưu đãi hàng tháng:</p>
                    <div class="flex flex-wrap gap-2 mb-4">
                        <a href="https://www.facebook.com/phuong75auto?locale=vi_VN" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 px-3 py-2 rounded-lg bg-[#1877F2] text-white text-xs font-bold hover:opacity-90 transition">
                            <i class="fa-brands fa-facebook-f"></i> Facebook
                        </a>
                        <a href="https://zalo.me/0931903842" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 px-3 py-2 rounded-lg bg-[#0068FF] text-white text-xs font-bold hover:opacity-90 transition">
                            <i class="fa-solid fa-comment-dots"></i> Zalo OA
                        </a>
                        <a href="tel:0931903842" class="inline-flex items-center gap-1.5 px-3 py-2 rounded-lg bg-brand text-white text-xs font-bold hover:bg-brand-dark transition">
                            <i class="fa-solid fa-phone"></i> 0931.903.842
                        </a>
                    </div>
                </div>
            </div>
        </div>
        <div class="bg-[#0F1218] border-t border-white/10 py-3.5">
            <div class="pa-container flex flex-col sm:flex-row items-center justify-between gap-2 text-[11px] text-gray-400 text-center">
                <p>© 2026 <strong>phuongauto.com</strong> – CÔNG TY TNHH TM&DV PHƯƠNG AUTO. All rights reserved.</p>
                <p>146 - 148 Lê Hiến Mai, Phường An Khê, TP Đà Nẵng</p>
            </div>
        </div>
    </footer>

    <!-- =========================================================
         CÁC NÚT LIÊN HỆ NỔI BẬT (ZALO, FACEBOOK, HOTLINE)
         Tương thích hoàn hảo trên máy tính và điện thoại
    ========================================================= -->
    <div class="floating-contact-dock" aria-label="Liên hệ nhanh Phương Auto">
        <a href="https://zalo.me/0931903842" target="_blank" rel="noopener noreferrer" class="floating-btn floating-btn-zalo" title="Chat Zalo Phương Auto">
            <span class="font-extrabold text-sm leading-none">Zalo</span>
            <span class="btn-label">Chat Zalo</span>
        </a>
        <a href="https://www.facebook.com/phuong75auto?locale=vi_VN" target="_blank" rel="noopener noreferrer" class="floating-btn floating-btn-fb" title="Fanpage Facebook Phương Auto">
            <i class="fa-brands fa-facebook-f text-base"></i>
            <span class="btn-label">Facebook</span>
        </a>
        <a href="tel:0931903842" class="floating-btn floating-btn-phone" title="Gọi Hotline 0931.903.842">
            <i class="fa-solid fa-phone-volume text-base"></i>
            <span class="btn-label">0931.903.842</span>
        </a>
    </div>

    <!-- =========================================================
         DRAWER GIỎ HÀNG (CHUẨN FLATSOME)
    ========================================================= -->
    <div id="cart-overlay" class="fixed inset-0 bg-black/50 z-[90] hidden"></div>
    <aside id="cart-drawer" class="fixed top-0 right-0 bottom-0 w-[92%] max-w-[390px] bg-white z-[95] translate-x-full transition-transform duration-300 flex flex-col shadow-2xl">
        <div class="px-4 py-3.5 bg-carbon text-white flex items-center justify-between border-b-2 border-brand">
            <h3 class="font-bold text-sm uppercase"><i class="fa-solid fa-cart-shopping text-brand mr-2"></i> Giỏ hàng của bạn</h3>
            <button id="close-cart-btn" type="button" aria-label="Đóng giỏ hàng" class="w-8 h-8 rounded-full bg-white/10 flex items-center justify-center">
                <i class="fa-solid fa-xmark"></i>
            </button>
        </div>
        <div id="cart-items-list" class="flex-1 overflow-y-auto p-4 space-y-3"></div>
        <div class="p-4 border-t border-gray-200 bg-gray-50 space-y-3">
            <div class="flex items-center justify-between text-sm">
                <span class="font-semibold text-gray-700">Tạm tính:</span>
                <span id="cart-total-price" class="font-extrabold text-base text-brand">0₫</span>
            </div>
            <div id="cart-checkout-box" class="space-y-2">
                <input id="checkout-phone" type="tel" placeholder="Nhập SĐT để đặt lịch lắp đặt..." class="w-full px-3 py-2 text-xs bg-white border border-gray-300 rounded-lg focus:outline-none focus:border-brand">
                <button id="checkout-submit-btn" type="button" class="w-full py-2.5 rounded-lg bg-brand hover:bg-brand-dark text-white font-bold text-xs uppercase transition">
                    Gửi đơn đặt lịch lắp đặt
                </button>
            </div>
            <div id="cart-feedback" class="hidden p-2.5 rounded-lg bg-green-50 border border-green-200 text-green-800 text-xs"></div>
        </div>
    </aside>

    <!-- =========================================================
         MODAL CHI TIẾT SẢN PHẨM / BÀI VIẾT / XEM ẢNH PHÓNG TO
    ========================================================= -->
    <div id="common-modal" class="fixed inset-0 bg-black/65 z-[100] hidden items-center justify-center p-3 sm:p-5">
        <div class="bg-white rounded-xl max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl relative">
            <button id="close-common-modal" type="button" aria-label="Đóng" class="sticky top-3 float-right mr-3 mt-3 z-10 w-8 h-8 rounded-full bg-gray-900/75 text-white flex items-center justify-center hover:bg-brand transition">
                <i class="fa-solid fa-xmark"></i>
            </button>
            <div id="common-modal-body" class="p-5 clear-both"></div>
        </div>
    </div>

    <!-- THÔNG BÁO TOAST GỌN NHẸ (KHÔNG DÙNG ALERT) -->
    <div id="toast-box" class="fixed bottom-5 left-1/2 -translate-x-1/2 z-[110] hidden px-4 py-2.5 rounded-full bg-carbon text-white text-xs font-semibold shadow-xl border border-white/15"></div>

    <!-- =========================================================
         JAVASCRIPT: DỮ LIỆU SẢN PHẨM, SLIDER 3S, LỌC, GIỎ HÀNG
    ========================================================= -->
    <script>
        /* -------------------------------------------------------
           HÀM XỬ LÝ LINK ẢNH GOOGLE DRIVE & FALLBACK AN TOÀN
        ------------------------------------------------------- */
        function gdriveImg(id, size = 800) {
            return `https://drive.google.com/thumbnail?id=${id}&sz=w${size}`;
        }

        function handleImgError(imgEl, fileId, fallbackText) {
            const step = parseInt(imgEl.dataset.errStep || '0', 10);
            if (step === 0 && fileId) {
                imgEl.dataset.errStep = '1';
                imgEl.src = `https://lh3.googleusercontent.com/d/${fileId}=w800`;
            } else if (step === 1) {
                imgEl.dataset.errStep = '2';
                const txt = encodeURIComponent(fallbackText || 'Phuong Auto');
                imgEl.src = `https://placehold.co/600x600/f3f4f6/374151?text=${txt}`;
            }
        }

        function formatVND(amount) {
            return amount.toString().replace(/\B(?=(\d{3})+(?!\d))/g, '.') + '₫';
        }

        function calcDiscountPercent(orig, sale) {
            if (!orig || orig <= sale) return 0;
            return Math.round(((orig - sale) / orig) * 100);
        }

        /* -------------------------------------------------------
           1. DANH SÁCH ĐẦY ĐỦ 23 SẢN PHẨM CHÍNH HÃNG PHƯƠNG AUTO
        ------------------------------------------------------- */
        const PRODUCTS = [
            // === NHÓM 1: MÀN HÌNH & ÂM THANH ===
            {
                id: 'p1',
                category: 'man-hinh',
                sub: 'man-hinh-android',
                subLabel: 'Màn hình Android ô tô',
                name: 'Màn Hình Z100 Zestech',
                imgId: '1LzU7l66kXTclnBLUJcEV1PgZ9s0lRwNg',
                originalPrice: 8400000,
                salePrice: 7400000,
                desc: 'Màn hình Android Zestech Z100 cấu hình RAM 4GB / ROM 64GB, tích hợp Vietmap, Google Maps, điều khiển giọng nói Kiki thông minh, bảo hành điện tử chính hãng 2 năm.'
            },
            {
                id: 'p2',
                category: 'man-hinh',
                sub: 'man-hinh-android',
                subLabel: 'Màn hình Android ô tô',
                name: 'Màn Hình DVD Android OledPro A3 PlaTinum',
                imgId: '1tZC9e54fy_V52g31HKq3MqvNLmComkRC',
                originalPrice: 7500000,
                salePrice: 6300000,
                desc: 'Màn hình DVD Android OledPro A3 Platinum độ phân giải sắc nét QLED, chạy đa nhiệm mượt mà, hỗ trợ kết nối sim 4G và DSP chỉnh âm thanh sống động.'
            },
            {
                id: 'p3',
                category: 'man-hinh',
                sub: 'man-hinh-android',
                subLabel: 'Màn hình Android ô tô',
                name: 'Màn hình ô tô thông minh Gotech G3',
                imgId: '14rvKFzdePxGGwnTkt-nEpg1_Q_9NoPvF',
                originalPrice: 8900000,
                salePrice: 7800000,
                desc: 'Màn hình ô tô thông minh Gotech G3 tích hợp trợ lý giọng nói Gotech Assistant, chia đôi màn hình, hỗ trợ kết nối Apple CarPlay không dây và camera an toàn.'
            },
            {
                id: 'p4',
                category: 'man-hinh',
                sub: 'man-hinh-android',
                subLabel: 'Màn hình Android ô tô',
                name: 'Màn Hình Teyes CC4 Pro',
                imgId: '1TaiIihAQVy2N-zHEvZw99XhYloiNvsxv',
                originalPrice: 14900000,
                salePrice: 12900000,
                desc: 'Màn hình cao cấp Teyes CC4 Pro với màn hình 2K siêu nét, hiệu ứng giao diện 3D trực quan, chip âm thanh chuyên nghiệp, lắp đặt cắm giắc zin hoàn toàn.'
            },
            {
                id: 'p5',
                category: 'man-hinh',
                sub: 'android-box',
                subLabel: 'Android Box ô tô',
                name: 'Android Box Texpad TP650 Plus',
                imgId: '1lzzCpPziESmFucaObp6M-ZVho3eYKE8q',
                originalPrice: 7800000,
                salePrice: 6500000,
                desc: 'Android Box TexPad TP650 Plus biến màn hình zin có Apple CarPlay thành màn hình Android thông minh chỉ với 1 dây cắm USB, giữ nguyên bảo hành hãng xe.'
            },
            {
                id: 'p6',
                category: 'man-hinh',
                sub: 'do-loa',
                subLabel: 'Độ loa & Âm thanh',
                name: 'Loa Sub ô tô Audison APBX 10DS',
                imgId: '1H3diUFgbZoVctUdN1hFFoMQdDNXvrvdT',
                originalPrice: 9500000,
                salePrice: 8200000,
                desc: 'Loa Sub hơi Audison APBX 10DS thương hiệu Ý danh tiếng, thiết kế thùng siêu mỏng tối ưu không gian cốp, tái tạo dải trầm uy lực, sâu và chắc tiếng.'
            },
            {
                id: 'p7',
                category: 'man-hinh',
                sub: 'do-loa',
                subLabel: 'Độ loa & Âm thanh',
                name: 'Loa cánh Rainbow SL C6.2',
                imgId: '1lFGu32Ejw8_AWZ4Ip2LHSZwxm7kz-GNt',
                originalPrice: 6800000,
                salePrice: 5900000,
                desc: 'Loa cánh phân tần 2-way Rainbow SL C6.2 công nghệ Đức, âm trung và treble tách bạch chi tiết, nâng tầm trải nghiệm nghe nhạc trong khoang lái.'
            },

            // === NHÓM 2: CAMERA & THIẾT BỊ AN TOÀN ===
            {
                id: 'p8',
                category: 'camera',
                sub: 'cam-hanh-trinh',
                subLabel: 'Camera hành trình',
                name: 'Camera hành trình Vietmap S720',
                imgId: '1rJTqf-IudE7Z-I9PNF_d9SloT7XOeYuR',
                originalPrice: 4190000,
                salePrice: 3690000,
                desc: 'Camera hành trình Vietmap S720 ghi hình độ phân giải 4K sắc nét ngày đêm, tích hợp cảnh báo biển báo giao thông và camera phạt nguội bằng giọng nói tiếng Việt.'
            },
            {
                id: 'p9',
                category: 'camera',
                sub: 'cam-hanh-trinh',
                subLabel: 'Camera hành trình',
                name: 'Camera hành trình 70mai A800SE SpeedEye',
                imgId: '1y7tzFaEj9B0_47ZOA7vFBUIIRW_DzdW-',
                originalPrice: 3890000,
                salePrice: 3290000,
                desc: 'Camera hành trình 70mai A800SE SpeedEye ghi hình 4K góc rộng, tích hợp GPS, cảnh báo ADAS và giám sát đỗ xe 24/7 an toàn.'
            },
            {
                id: 'p10',
                category: 'camera',
                sub: 'cam-360',
                subLabel: 'Camera 360 độ ô tô',
                name: 'Camera 360 ô tô TexPad Zone 4 Plus',
                imgId: '1cVhdCOBPo1PBcysohPNzWues-typv640',
                originalPrice: 16500000,
                salePrice: 13800000,
                desc: 'Hệ thống Camera 360 TexPad Zone 4 Plus sử dụng mắt camera Sony sắc nét, hiển thị toàn cảnh xóa điểm mù quanh xe, tự động đánh lái theo vô lăng.'
            },
            {
                id: 'p11',
                category: 'camera',
                sub: 'tpms',
                subLabel: 'Cảm biến áp suất lốp (TPMS)',
                name: 'Cảm Biến Áp Suất Lốp Ô Tô TexPad TX900',
                imgId: '1grVSNuxtImpuFVIvnDrUikuaaJ00GA2Q',
                originalPrice: 3200000,
                salePrice: 2650000,
                desc: 'Cảm biến áp suất lốp van trong TexPad TX900 theo dõi chính xác áp suất và nhiệt độ 4 bánh theo thời gian thực, cảnh báo tức thì khi lốp non hơi hoặc quá nhiệt.'
            },
            {
                id: 'p12',
                category: 'camera',
                sub: 'cam-bien-va-cham',
                subLabel: 'Cảm biến va chạm',
                name: 'Cảm biến lùi TexPad Zone 3 Sensor',
                imgId: '1QrWiXWd-GC15sU3o5Y8jpiheFbtMyVTp',
                originalPrice: 2400000,
                salePrice: 1950000,
                desc: 'Cảm biến lùi TexPad Zone 3 Sensor phát hiện chướng ngại vật phía sau với độ nhạy cao, cảnh báo âm thanh và khoảng cách giúp lùi đỗ xe an toàn tuyệt đối.'
            },

            // === NHÓM 3: NỘI THẤT & TIỆN NGHI TRONG XE ===
            {
                id: 'p13',
                category: 'noi-that',
                sub: 'boc-ghe-da',
                subLabel: 'Bọc ghế da ô tô',
                name: 'Bọc Ghế Da Ô Tô Nappa',
                imgId: '1gHpjY5t6n2WyMBIHO5VSk-S3-QT46akc',
                originalPrice: 9500000,
                salePrice: 7900000,
                desc: 'Bọc ghế da Nappa cao cấp bề mặt mịn mát, thoáng khí, không mùi, may đo ôm form chuẩn từng dòng xe với đường chỉ sắc sảo nâng tầm khoang nội thất.'
            },
            {
                id: 'p14',
                category: 'noi-that',
                sub: 'boc-ghe-da',
                subLabel: 'Bọc ghế da ô tô',
                name: 'Bọc ghế da công nghiệp cho ô tô',
                imgId: '1Nb5-cO3brIj2ezYl0DM2FeToraLmQPUN',
                originalPrice: 5800000,
                salePrice: 4900000,
                desc: 'Bọc ghế da công nghiệp loại 1 bền bỉ, chống thấm nước, dễ dàng vệ sinh lau chùi, đa dạng màu sắc phối theo phong thủy và nội thất xe.'
            },
            {
                id: 'p15',
                category: 'noi-that',
                sub: 'tham-lot-san',
                subLabel: 'Thảm lót sàn ô tô',
                name: 'Thảm Lót Sàn ô tô Kata',
                imgId: '1lg3cEcllr-CQMEXT4vCo3EIiejl74Ip2',
                originalPrice: 2390000,
                salePrice: 1990000,
                desc: 'Thảm lót sàn ô tô Kata làm từ PVC nguyên sinh đạt chuẩn an toàn, không mùi, chống trơn trượt, chống nước tuyệt đối, cắt CNC chuẩn từng đời xe.'
            },
            {
                id: 'p16',
                category: 'noi-that',
                sub: 'tham-lot-san',
                subLabel: 'Thảm lót sàn ô tô',
                name: 'Thảm lót sàn ô tô Kardo',
                imgId: '1AWSosI9HzvhRmlz5FkRY0CCtgurHa-A6',
                originalPrice: 2890000,
                salePrice: 2450000,
                desc: 'Thảm lót sàn đúc khuôn 3D TPE Kardo thiết kế thành cao ngăn bụi bẩn và nước tràn ra sàn nỉ zin, bền đẹp trên 10 năm sử dụng.'
            },
            {
                id: 'p17',
                category: 'noi-that',
                sub: 'tran-sao',
                subLabel: 'Độ trần sao / Bọc trần',
                name: 'Led trần sao rơi (360 bóng)',
                imgId: '1DG7Gt4dP9Zhkc4D1NexfMX48CtneVjOA',
                originalPrice: 6500000,
                salePrice: 5400000,
                desc: 'Gói độ trần sao rơi 360 sợi quang kết hợp hiệu ứng sao băng lấp lánh, tùy chỉnh 64 màu qua app điện thoại, biến khoang xe sang trọng như Rolls-Royce.'
            },
            {
                id: 'p18',
                category: 'noi-that',
                sub: 'cua-hit',
                subLabel: 'Cửa hít tự động',
                name: 'Cửa hít ô tô tự động Master Door',
                imgId: '1Yu_EACTGqjhRSOd1hFlC5PZKncWrW1nW',
                originalPrice: 14500000,
                salePrice: 12200000,
                desc: 'Cửa hít tự động Master Door giúp đóng cửa xe nhẹ nhàng êm ái không cần dùng lực mạnh, tích hợp cảm biến chống kẹt tay an toàn cho trẻ nhỏ.'
            },
            {
                id: 'p19',
                category: 'noi-that',
                sub: 'smartkey',
                subLabel: 'Đề nổ từ xa Smartkey',
                name: 'Smartkey Ô Tô DSmart - Chìa Khóa Thông Minh Thế Hệ Mới',
                imgId: '16-iOHohmiLJS43Rglte04zGcrSRyZvlT',
                originalPrice: 4800000,
                salePrice: 3950000,
                desc: 'Bộ chìa khóa thông minh Smartkey DSmart hỗ trợ đề nổ từ xa làm mát khoang xe trước khi lên, tự động lock/unlock khi lại gần hoặc rời xa xe.'
            },

            // === NHÓM 4: ĐỘ ĐÈN & NGOẠI THẤT ===
            {
                id: 'p20',
                category: 'do-den',
                sub: 'do-den-tang-sang',
                subLabel: 'Độ đèn tăng sáng',
                name: 'Đèn bi Laser Mini Xlight F+ Ultra',
                imgId: '1cJXv9u8ruNaqqHia9vMtct-HHPs81cwm',
                originalPrice: 11500000,
                salePrice: 9800000,
                desc: 'Đèn Bi Laser Mini X-Light F+ Ultra kích thước nhỏ gọn 1.8 inch chuyên trị các dòng xe chóa hẹp, ánh sáng cos mịn rộng, pha Laser chiếu xa vượt trội không chói mắt.'
            },
            {
                id: 'p21',
                category: 'do-den',
                sub: 'led-noi-that',
                subLabel: 'Đèn LED nội thất',
                name: 'Bộ đèn LED khoang nội thất Ambient light V3 cao cấp',
                imgId: '1RyV6gmXqICgSLpfOFsGL2SHiPeZ6agkx',
                originalPrice: 4500000,
                salePrice: 3750000,
                desc: 'Bộ đèn LED nội thất Ambient Light V3 với 18–22 chi tiết ánh sáng mềm mượt, đổi màu 64 chế độ, nháy theo nhịp điệu âm thanh cực kỳ ấn tượng về đêm.'
            },
            {
                id: 'p22',
                category: 'do-den',
                sub: 'phim-cach-nhiet',
                subLabel: 'Dán phim cách nhiệt',
                name: 'Phim Cách Nhiệt 3M CR20 Cho Kính Sườn Giữa Xe Ô Tô',
                imgId: '1yTAntL8hY5wy3nkVgvMleeqsfP_MZVpV',
                originalPrice: 6200000,
                salePrice: 5200000,
                desc: 'Phim cách nhiệt quang học 3M Crystalline CR20 chính hãng Mỹ với 200 lớp phim quang học, cản 99.9% tia UV, chống nóng vượt trội và đảm bảo riêng tư.'
            },
            {
                id: 'p23',
                category: 'do-den',
                sub: 'phu-kien',
                subLabel: 'Phụ kiện trang trí',
                name: 'Vè che mưa xe Chevrolet Aveo (2011-2025) ABS cao cấp viền Inox',
                imgId: '1ulCe8i9-TnMJLsFirqc7Wa8p4zA3Q61I',
                originalPrice: 650000,
                salePrice: 520000,
                desc: 'Bộ 4 vè che mưa nhựa ABS nguyên sinh viền Inox sáng bóng dành cho Chevrolet Aveo (2011–2025), cản nước mưa hắt vào kính và tăng vẻ thể thao cho xe.'
            }
        ];

        /* -------------------------------------------------------
           2. 10 ẢNH THI CÔNG THỰC TẾ TẠI PHƯƠNG AUTO
        ------------------------------------------------------- */
        const REAL_PHOTOS = [
            { id: '1MNb6aSWUDnvmTpBsEkFSINoWqw-baB8F', title: 'Thi công nâng cấp phụ kiện ô tô thực tế tại Phương Auto #1' },
            { id: '1-cOVeygdnAjZKZh9qKAqkYu9_A0Oq5ZG', title: 'Thi công nâng cấp phụ kiện ô tô thực tế tại Phương Auto #2' },
            { id: '1zAxv0NsNXjnYdAxOqhk7UV7Vyu0G12i8', title: 'Thi công nâng cấp phụ kiện ô tô thực tế tại Phương Auto #3' },
            { id: '1BGTBC42ViRdZ_x7rtrHaCT2MAGS8W1_3', title: 'Thi công nâng cấp phụ kiện ô tô thực tế tại Phương Auto #4' },
            { id: '1rkxNAaXAOtlq8cc2EfadGJZhEwicVsaQ', title: 'Thi công nâng cấp phụ kiện ô tô thực tế tại Phương Auto #5' },
            { id: '1k6BtZB1YwuObW0aXq4DTPIi4OwntG4rv', title: 'Thi công nâng cấp phụ kiện ô tô thực tế tại Phương Auto #6' },
            { id: '1n8yc-U7EmXg2r21HtTsMaFVM1-jthRQx', title: 'Thi công nâng cấp phụ kiện ô tô thực tế tại Phương Auto #7' },
            { id: '1joDyCJEgLyoIp4Sofge_dGFmTln2Y1V-', title: 'Thi công nâng cấp phụ kiện ô tô thực tế tại Phương Auto #8' },
            { id: '1dVHP6XVChVjierGMDZE3IwHHKs0Kh0Jm', title: 'Thi công nâng cấp phụ kiện ô tô thực tế tại Phương Auto #9' },
            { id: '152EvEMm724f4NKb5hm0b65odkey_FCYX', title: 'Thi công nâng cấp phụ kiện ô tô thực tế tại Phương Auto #10' }
        ];

        /* -------------------------------------------------------
           3. DANH MỤC BÀI VIẾT / TIN TỨC TRANG CHỦ
        ------------------------------------------------------- */
        const BLOG_POSTS = [
            {
                id: 'b1',
                cat: 'tu-van',
                catLabel: 'Tư vấn sản phẩm',
                date: '10/12/2026',
                title: 'Kinh nghiệm chọn Màn hình Android Zestech, Teyes, OledPro phù hợp dòng xe',
                imgId: '1LzU7l66kXTclnBLUJcEV1PgZ9s0lRwNg',
                excerpt: 'So sánh chi tiết cấu hình, độ sắc nét và tính năng dẫn đường giữa các dòng màn hình Android bán chạy nhất tại Phương Auto.',
                content: 'Khi nâng cấp màn hình Android ô tô, chủ xe cần quan tâm đến 3 yếu tố chính: cấu hình RAM/ROM, chất lượng tấm nền hiển thị (IPS/QLED/2K) và chế độ bảo hành điện tử. Với nhu cầu cơ bản và ổn định cao, Zestech Z100 và OledPro A3 Platinum là lựa chọn tối ưu chi phí. Nếu bạn ưu tiên trải nghiệm hình ảnh 2K và âm thanh chuyên sâu, Teyes CC4 Pro sẽ mang lại sự khác biệt rõ rệt. Tại Phương Auto Đà Nẵng, mọi sản phẩm đều được lắp đặt cắm giắc zin 100%, không ảnh hưởng hệ thống điện nguyên bản.'
            },
            {
                id: 'b2',
                cat: 'tu-van',
                catLabel: 'Tư vấn sản phẩm',
                date: '06/12/2026',
                title: 'Lắp Camera 360 TexPad Zone 4 Plus có ảnh hưởng bảo hành hãng không?',
                imgId: '1cVhdCOBPo1PBcysohPNzWues-typv640',
                excerpt: 'Giải đáp thắc mắc phổ biến của các chủ xe mới khi muốn nâng cấp Camera 360 độ xóa điểm mù an toàn khi đi phố đông.',
                content: 'Camera 360 TexPad Zone 4 Plus được thiết kế với bộ dây giắc chuyển chuẩn theo từng dòng xe, giúp kỹ thuật viên thi công nhanh gọn mà không cần cắt trích dây điện zin. Hình ảnh hiển thị sắc nét ngay cả trong điều kiện thiếu sáng, tự động bật góc nhìn khi xi-nhan hoặc vào số lùi, hỗ trợ đắc lực cho người mới lái và khi di chuyển trong các tuyến phố hẹp tại Đà Nẵng.'
            },
            {
                id: 'b3',
                cat: 'kinh-nghiem',
                catLabel: 'Kinh nghiệm chăm sóc xe',
                date: '02/12/2026',
                title: 'Tại sao nên dán Phim cách nhiệt 3M Crystalline CR20 cho mùa nắng miền Trung?',
                imgId: '1yTAntL8hY5wy3nkVgvMleeqsfP_MZVpV',
                excerpt: 'Khả năng cách nhiệt quang học 200 lớp của dòng phim 3M chính hãng giúp giảm nhiệt khoang lái và bảo vệ nội thất da hiệu quả.',
                content: 'Thời tiết nắng nóng kéo dài tại Đà Nẵng dễ khiến khoang xe bị hấp nhiệt, điều hòa phải hoạt động quá tải và làm nhanh lão hóa taplo, ghế da. Dán phim cách nhiệt 3M Crystalline CR20 sử dụng công nghệ quang học phi kim loại không gây nhiễu sóng GPS/ETC, cản đến 99,9% tia UV và mang lại không gian mát mẻ, dịu mắt suốt hành trình.'
            },
            {
                id: 'b4',
                cat: 'kinh-nghiem',
                catLabel: 'Kinh nghiệm chăm sóc xe',
                date: '28/11/2026',
                title: 'Nên bọc ghế da Nappa hay da công nghiệp? Cách phân biệt & bảo dưỡng bền đẹp',
                imgId: '1gHpjY5t6n2WyMBIHO5VSk-S3-QT46akc',
                excerpt: 'Tìm hiểu ưu nhược điểm của da Nappa cao cấp và da công nghiệp để lựa chọn gói nâng cấp nội thất ưng ý nhất.',
                content: 'Bọc ghế da Nappa mang lại cảm giác ngồi mềm mịn, thoáng khí và độ thẩm mỹ sang trọng vượt trội, rất phù hợp cho xe gia đình sử dụng lâu dài. Trong khi đó, da công nghiệp loại 1 có lợi thế về giá thành hợp lý, chống thấm tốt và dễ lau chùi. Phương Auto nhận may đo phối màu theo yêu cầu, bảo hành đường chỉ và bề mặt da uy tín tại xưởng.'
            }
        ];

        /* -------------------------------------------------------
           4. RENDER CARD SẢN PHẨM CHUẨN FLATSOME
        ------------------------------------------------------- */
        function createProductCardHTML(p) {
            const discount = calcDiscountPercent(p.originalPrice, p.salePrice);
            return `
                <article class="flatsome-card group">
                    <div class="flatsome-thumb cursor-pointer" onclick="openProductModal('${p.id}')">
                        ${discount > 0 ? `<span class="flatsome-sale-badge">-${discount}%</span>` : ''}
                        <img
                            src="${gdriveImg(p.imgId, 600)}"
                            alt="${p.name}"
                            loading="lazy"
                            onerror="handleImgError(this, '${p.imgId}', '${p.name.substring(0, 18)}')"
                        >
                    </div>
                    <div class="p-2.5 sm:p-3 flex-1 flex flex-col justify-between">
                        <div>
                            <p class="text-[10px] text-gray-400 uppercase tracking-wide mb-1">${p.subLabel}</p>
                            <h3 class="flatsome-product-title cursor-pointer" onclick="openProductModal('${p.id}')">
                                ${p.name}
                            </h3>
                        </div>
                        <div class="pt-1.5 mt-auto">
                            <div class="flex flex-wrap items-baseline gap-x-2 gap-y-0.5 mb-2.5">
                                <span class="text-xs text-gray-400 line-through">${formatVND(p.originalPrice)}</span>
                                <span class="text-sm sm:text-[15px] font-extrabold text-brand">${formatVND(p.salePrice)}</span>
                            </div>
                            <div class="grid grid-cols-2 gap-1.5">
                                <button type="button" onclick="addToCart('${p.id}')" class="py-1.5 px-2 rounded bg-brand hover:bg-brand-dark text-white text-[11px] font-bold transition text-center">
                                    Thêm giỏ
                                </button>
                                <button type="button" onclick="openProductModal('${p.id}')" class="py-1.5 px-2 rounded bg-gray-100 hover:bg-gray-200 text-gray-800 text-[11px] font-semibold transition text-center">
                                    Chi tiết
                                </button>
                            </div>
                        </div>
                    </div>
                </article>
            `;
        }

        function renderCategoryGrid(catKey, subKey = 'all') {
            const container = document.getElementById(`grid-${catKey}`);
            if (!container) return;
            const list = PRODUCTS.filter(p => p.category === catKey && (subKey === 'all' || p.sub === subKey));
            container.innerHTML = list.map(createProductCardHTML).join('');
        }

        function selectSubcategory(catKey, subKey) {
            renderCategoryGrid(catKey, subKey);
            const group = document.querySelector(`[data-filter-group="${catKey}"]`);
            if (group) {
                group.querySelectorAll('.sub-tab-btn').forEach(btn => {
                    const isActive = btn.dataset.sub === subKey;
                    btn.className = isActive
                        ? 'sub-tab-btn px-2.5 py-1 rounded text-xs font-semibold bg-brand text-white transition'
                        : 'sub-tab-btn px-2.5 py-1 rounded text-xs font-semibold bg-white border border-gray-200 text-gray-700 hover:border-brand hover:text-brand transition';
                });
            }
        }

        /* -------------------------------------------------------
           5. RENDER ẢNH THỰC TẾ & BÀI VIẾT TRANG CHỦ
        ------------------------------------------------------- */
        function renderRealGallery() {
            const grid = document.getElementById('real-gallery-grid');
            if (!grid) return;
            grid.innerHTML = REAL_PHOTOS.map((photo, idx) => `
                <div class="overflow-hidden rounded-lg border border-gray-200 bg-gray-100 aspect-[4/3] cursor-pointer group" onclick="openLightbox('${photo.id}', '${photo.title}')">
                    <img
                        src="${gdriveImg(photo.id, 600)}"
                        alt="${photo.title}"
                        loading="lazy"
                        onerror="handleImgError(this, '${photo.id}', 'Anh thuc te ${idx + 1}')"
                        class="w-full h-full object-cover group-hover:scale-105 transition duration-300"
                    >
                </div>
            `).join('');
        }

        function renderPosts(cat = 'all') {
            const grid = document.getElementById('blog-posts-grid');
            if (!grid) return;
            const filtered = cat === 'all' ? BLOG_POSTS : BLOG_POSTS.filter(b => b.cat === cat);
            grid.innerHTML = filtered.map(post => `
                <article class="bg-white border border-gray-200 rounded-xl overflow-hidden flex flex-col hover:shadow-md transition">
                    <div class="aspect-[16/10] bg-gray-100 overflow-hidden cursor-pointer" onclick="openPostModal('${post.id}')">
                        <img
                            src="${gdriveImg(post.imgId, 700)}"
                            alt="${post.title}"
                            loading="lazy"
                            onerror="handleImgError(this, '${post.imgId}', 'Tin tuc')"
                            class="w-full h-full object-cover hover:scale-105 transition duration-300"
                        >
                    </div>
                    <div class="p-4 flex-1 flex flex-col justify-between">
                        <div>
                            <div class="flex items-center justify-between text-[11px] text-gray-400 mb-1.5">
                                <span class="font-semibold text-brand">${post.catLabel}</span>
                                <span>${post.date}</span>
                            </div>
                            <h3 class="text-sm font-bold text-carbon leading-snug mb-2 cursor-pointer hover:text-brand transition" onclick="openPostModal('${post.id}')">
                                ${post.title}
                            </h3>
                            <p class="text-xs text-gray-600 leading-relaxed mb-3">${post.excerpt}</p>
                        </div>
                        <button type="button" onclick="openPostModal('${post.id}')" class="text-left text-xs font-bold text-brand hover:underline">
                            Đọc chi tiết →
                        </button>
                    </div>
                </article>
            `).join('');
        }

        function filterPosts(cat) {
            renderPosts(cat);
            document.querySelectorAll('.post-tab-btn').forEach(btn => {
                const active = btn.dataset.postCat === cat;
                btn.className = active
                    ? 'post-tab-btn px-2.5 py-1 rounded text-xs font-semibold bg-brand text-white transition'
                    : 'post-tab-btn px-2.5 py-1 rounded text-xs font-semibold bg-white border border-gray-200 text-gray-700 hover:border-brand transition';
            });
        }

        /* -------------------------------------------------------
           6. HERO BANNER SLIDER TỰ TRƯỢT 3 GIÂY + VUỐT MOBILE
        ------------------------------------------------------- */
        let currentSlide = 0;
        const totalSlides = 2;
        let sliderTimer = null;

        function goToSlide(index) {
            currentSlide = (index + totalSlides) % totalSlides;
            const track = document.getElementById('hero-track');
            if (track) {
                track.style.transform = `translateX(-${currentSlide * 100}%)`;
            }
            document.querySelectorAll('.hero-dot').forEach((dot, i) => {
                if (i === currentSlide) {
                    dot.classList.remove('w-2.5', 'bg-white/60');
                    dot.classList.add('w-6', 'bg-brand');
                } else {
                    dot.classList.remove('w-6', 'bg-brand');
                    dot.classList.add('w-2.5', 'bg-white/60');
                }
            });
        }

        function startAutoSlide() {
            stopAutoSlide();
            sliderTimer = setInterval(() => {
                goToSlide(currentSlide + 1);
            }, 3000); // Tự trượt sau mỗi 3 giây
        }

        function stopAutoSlide() {
            if (sliderTimer) clearInterval(sliderTimer);
        }

        /* -------------------------------------------------------
           7. GIỎ HÀNG TƯƠNG TÁC (KHÔNG DÙNG ALERT)
        ------------------------------------------------------- */
        let cart = [];

        function showToast(message) {
            const toast = document.getElementById('toast-box');
            toast.textContent = message;
            toast.classList.remove('hidden');
            clearTimeout(window.__toastTimer);
            window.__toastTimer = setTimeout(() => {
                toast.classList.add('hidden');
            }, 2500);
        }

        function addToCart(productId) {
            const product = PRODUCTS.find(p => p.id === productId);
            if (!product) return;
            const existing = cart.find(item => item.id === productId);
            if (existing) {
                existing.qty += 1;
            } else {
                cart.push({ ...product, qty: 1 });
            }
            updateCartUI();
            showToast(`Đã thêm "${product.name}" vào giỏ hàng`);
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
            const countBadge = document.getElementById('cart-count-badge');
            const listEl = document.getElementById('cart-items-list');
            const totalEl = document.getElementById('cart-total-price');

            const totalQty = cart.reduce((sum, i) => sum + i.qty, 0);
            const totalPrice = cart.reduce((sum, i) => sum + i.salePrice * i.qty, 0);

            countBadge.textContent = totalQty;
            totalEl.textContent = formatVND(totalPrice);

            if (cart.length === 0) {
                listEl.innerHTML = `
                    <div class="text-center py-10 text-gray-400">
                        <i class="fa-solid fa-cart-arrow-down text-3xl mb-2"></i>
                        <p class="text-xs">Giỏ hàng của bạn đang trống.</p>
                    </div>
                `;
                return;
            }

            listEl.innerHTML = cart.map(item => `
                <div class="flex gap-3 p-2.5 bg-gray-50 rounded-lg border border-gray-200 items-center">
                    <img src="${gdriveImg(item.imgId, 200)}" alt="${item.name}" onerror="handleImgError(this, '${item.imgId}', 'SP')" class="w-14 h-14 rounded object-cover shrink-0 bg-white border border-gray-200">
                    <div class="flex-1 min-w-0">
                        <p class="text-xs font-bold text-gray-800 leading-snug mb-1">${item.name}</p>
                        <p class="text-xs font-extrabold text-brand">${formatVND(item.salePrice)}</p>
                    </div>
                    <div class="flex items-center gap-1 shrink-0">
                        <button type="button" onclick="changeCartQty('${item.id}', -1)" class="w-6 h-6 rounded bg-white border border-gray-300 text-xs font-bold">-</button>
                        <span class="w-6 text-center text-xs font-bold">${item.qty}</span>
                        <button type="button" onclick="changeCartQty('${item.id}', 1)" class="w-6 h-6 rounded bg-white border border-gray-300 text-xs font-bold">+</button>
                    </div>
                </div>
            `).join('');
        }

        /* -------------------------------------------------------
           8. MODAL CHI TIẾT SẢN PHẨM, BÀI VIẾT, PHÓNG TO ẢNH
        ------------------------------------------------------- */
        function openCommonModal(html) {
            const modal = document.getElementById('common-modal');
            document.getElementById('common-modal-body').innerHTML = html;
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeCommonModal() {
            const modal = document.getElementById('common-modal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        function openProductModal(productId) {
            const p = PRODUCTS.find(item => item.id === productId);
            if (!p) return;
            const discount = calcDiscountPercent(p.originalPrice, p.salePrice);
            openCommonModal(`
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-5 items-start">
                    <div class="relative rounded-lg overflow-hidden border border-gray-200 bg-gray-50 aspect-square">
                        ${discount > 0 ? `<span class="flatsome-sale-badge">-${discount}%</span>` : ''}
                        <img src="${gdriveImg(p.imgId, 900)}" alt="${p.name}" onerror="handleImgError(this, '${p.imgId}', 'Phuong Auto')" class="w-full h-full object-cover">
                    </div>
                    <div>
                        <p class="text-xs font-semibold text-gray-400 uppercase mb-1">${p.subLabel}</p>
                        <h3 class="text-base sm:text-lg font-extrabold text-carbon leading-snug mb-2">${p.name}</h3>
                        <div class="flex items-baseline gap-2.5 mb-3">
                            <span class="text-sm text-gray-400 line-through">${formatVND(p.originalPrice)}</span>
                            <span class="text-xl font-extrabold text-brand">${formatVND(p.salePrice)}</span>
                        </div>
                        <p class="text-xs sm:text-sm text-gray-600 leading-relaxed mb-4">${p.desc}</p>
                        <ul class="text-xs text-gray-700 space-y-1.5 mb-4 bg-gray-50 p-3 rounded-lg border border-gray-100">
                            <li><i class="fa-solid fa-check text-brand mr-1.5"></i> Hỗ trợ lắp đặt tận tâm tại 146-148 Lê Hiến Mai, Đà Nẵng</li>
                            <li><i class="fa-solid fa-check text-brand mr-1.5"></i> Cắm giắc zin 100% – Bảo hành điện tử chính hãng</li>
                            <li><i class="fa-solid fa-check text-brand mr-1.5"></i> Tư vấn kỹ thuật trực tiếp: <strong>0931.903.842</strong></li>
                        </ul>
                        <div class="flex flex-wrap gap-2">
                            <button type="button" onclick="addToCart('${p.id}'); closeCommonModal();" class="flex-1 py-2.5 px-4 rounded-lg bg-brand hover:bg-brand-dark text-white text-xs font-bold uppercase transition">
                                <i class="fa-solid fa-cart-plus mr-1"></i> Thêm vào giỏ
                            </button>
                            <a href="https://zalo.me/0931903842" target="_blank" rel="noopener noreferrer" class="py-2.5 px-4 rounded-lg bg-[#0068FF] text-white text-xs font-bold uppercase transition">
                                Tư vấn Zalo
                            </a>
                        </div>
                    </div>
                </div>
            `);
        }

        function openPostModal(postId) {
            const post = BLOG_POSTS.find(b => b.id === postId);
            if (!post) return;
            openCommonModal(`
                <div>
                    <p class="text-xs font-bold text-brand uppercase mb-1">${post.catLabel} • ${post.date}</p>
                    <h3 class="text-lg font-extrabold text-carbon leading-snug mb-3">${post.title}</h3>
                    <img src="${gdriveImg(post.imgId, 900)}" alt="${post.title}" onerror="handleImgError(this, '${post.imgId}', 'Tin tuc')" class="w-full max-h-72 object-cover rounded-lg mb-4 border border-gray-200">
                    <p class="text-sm text-gray-700 leading-relaxed mb-4">${post.content}</p>
                    <div class="p-3.5 rounded-lg bg-gray-50 border border-gray-200 text-xs text-gray-700 flex flex-wrap items-center justify-between gap-2">
                        <span>Cần tư vấn chi tiết cho dòng xe của bạn?</span>
                        <a href="tel:0931903842" class="font-bold text-brand hover:underline">Gọi Hotline: 0931.903.842</a>
                    </div>
                </div>
            `);
        }

        function openLightbox(fileId, caption) {
            openCommonModal(`
                <div class="text-center">
                    <img src="${gdriveImg(fileId, 1200)}" alt="${caption}" onerror="handleImgError(this, '${fileId}', 'Phuong Auto')" class="w-full max-h-[70vh] object-contain rounded-lg mx-auto bg-gray-100">
                    <p class="text-xs sm:text-sm font-semibold text-gray-700 mt-3">${caption}</p>
                </div>
            `);
        }

        /* -------------------------------------------------------
           9. TÌM KIẾM SẢN PHẨM TRỰC TIẾP TRÊN HEADER
        ------------------------------------------------------- */
        function setupSearch() {
            const input = document.getElementById('search-input');
            const box = document.getElementById('search-results-box');
            const form = document.getElementById('search-form');

            function performSearch() {
                const q = input.value.trim().toLowerCase();
                if (!q) {
                    box.classList.add('hidden');
                    return;
                }
                const matches = PRODUCTS.filter(p =>
                    p.name.toLowerCase().includes(q) || p.subLabel.toLowerCase().includes(q)
                );

                if (matches.length === 0) {
                    box.innerHTML = `<div class="p-3.5 text-xs text-gray-500 text-center">Không tìm thấy sản phẩm phù hợp với "${input.value}".</div>`;
                } else {
                    box.innerHTML = matches.map(p => `
                        <div onclick="openProductModal('${p.id}'); document.getElementById('search-results-box').classList.add('hidden');" class="flex items-center gap-3 p-2.5 hover:bg-gray-50 cursor-pointer">
                            <img src="${gdriveImg(p.imgId, 150)}" alt="${p.name}" onerror="handleImgError(this, '${p.imgId}', 'SP')" class="w-11 h-11 rounded object-cover border border-gray-200 shrink-0">
                            <div class="min-w-0 flex-1">
                                <p class="text-xs font-bold text-gray-800 leading-snug">${p.name}</p>
                                <p class="text-xs font-extrabold text-brand">${formatVND(p.salePrice)}</p>
                            </div>
                        </div>
                    `).join('');
                }
                box.classList.remove('hidden');
            }

            input.addEventListener('input', performSearch);
            form.addEventListener('submit', e => {
                e.preventDefault();
                performSearch();
            });
            document.addEventListener('click', e => {
                if (!form.contains(e.target) && !box.contains(e.target)) {
                    box.classList.add('hidden');
                }
            });
        }

        /* -------------------------------------------------------
           10. KHỞI TẠO TOÀN BỘ ỨNG DỤNG KHI TẢI TRANG
        ------------------------------------------------------- */
        window.addEventListener('DOMContentLoaded', () => {
            // Render toàn bộ 4 danh mục sản phẩm
            renderCategoryGrid('man-hinh', 'all');
            renderCategoryGrid('camera', 'all');
            renderCategoryGrid('noi-that', 'all');
            renderCategoryGrid('do-den', 'all');

            // Render 10 ảnh thực tế & bài viết trang chủ
            renderRealGallery();
            renderPosts('all');
            updateCartUI();
            setupSearch();

            // Khởi chạy Banner tự trượt 3 giây
            startAutoSlide();

            document.getElementById('hero-prev').addEventListener('click', () => {
                goToSlide(currentSlide - 1);
                startAutoSlide();
            });
            document.getElementById('hero-next').addEventListener('click', () => {
                goToSlide(currentSlide + 1);
                startAutoSlide();
            });
            document.querySelectorAll('.hero-dot').forEach(dot => {
                dot.addEventListener('click', () => {
                    goToSlide(parseInt(dot.dataset.slide, 10));
                    startAutoSlide();
                });
            });

            // Hỗ trợ vuốt cảm ứng banner trên điện thoại
            const heroEl = document.getElementById('hero-slider');
            let touchStartX = 0;
            heroEl.addEventListener('touchstart', e => {
                touchStartX = e.changedTouches[0].screenX;
                stopAutoSlide();
            }, { passive: true });
            heroEl.addEventListener('touchend', e => {
                const diff = e.changedTouches[0].screenX - touchStartX;
                if (diff < -40) goToSlide(currentSlide + 1);
                if (diff > 40) goToSlide(currentSlide - 1);
                startAutoSlide();
            }, { passive: true });

            // Điều khiển Drawer Menu Mobile
            const mobileOverlay = document.getElementById('mobile-menu-overlay');
            const mobileDrawer = document.getElementById('mobile-menu-drawer');
            function toggleMobileMenu(show) {
                mobileOverlay.classList.toggle('hidden', !show);
                mobileDrawer.classList.toggle('-translate-x-full', !show);
            }
            document.getElementById('open-mobile-menu').addEventListener('click', () => toggleMobileMenu(true));
            document.getElementById('close-mobile-menu').addEventListener('click', () => toggleMobileMenu(false));
            mobileOverlay.addEventListener('click', () => toggleMobileMenu(false));
            document.querySelectorAll('.mobile-nav-close').forEach(a => {
                a.addEventListener('click', () => toggleMobileMenu(false));
            });

            // Điều khiển Drawer Giỏ hàng
            const cartOverlay = document.getElementById('cart-overlay');
            const cartDrawer = document.getElementById('cart-drawer');
            function toggleCart(show) {
                cartOverlay.classList.toggle('hidden', !show);
                cartDrawer.classList.toggle('translate-x-full', !show);
            }
            document.getElementById('open-cart-btn').addEventListener('click', () => toggleCart(true));
            document.getElementById('close-cart-btn').addEventListener('click', () => toggleCart(false));
            cartOverlay.addEventListener('click', () => toggleCart(false));

            // Xử lý gửi đơn từ giỏ hàng
            document.getElementById('checkout-submit-btn').addEventListener('click', () => {
                const phoneInput = document.getElementById('checkout-phone');
                const fb = document.getElementById('cart-feedback');
                if (cart.length === 0) {
                    fb.className = 'p-2.5 rounded-lg bg-amber-50 border border-amber-200 text-amber-800 text-xs';
                    fb.textContent = 'Vui lòng thêm sản phẩm vào giỏ hàng trước khi gửi đơn.';
                    return;
                }
                if (!phoneInput.value.trim()) {
                    fb.className = 'p-2.5 rounded-lg bg-amber-50 border border-amber-200 text-amber-800 text-xs';
                    fb.textContent = 'Vui lòng nhập số điện thoại để Phương Auto xác nhận lịch lắp đặt.';
                    phoneInput.focus();
                    return;
                }
                fb.className = 'p-2.5 rounded-lg bg-green-50 border border-green-200 text-green-800 text-xs';
                fb.textContent = `Cảm ơn quý khách! Phương Auto đã nhận đơn đặt lịch cho SĐT ${phoneInput.value.trim()} và sẽ liên hệ ngay.`;
                cart = [];
                phoneInput.value = '';
                updateCartUI();
            });

            // Xử lý Form Yêu cầu & Báo giá trên trang chủ
            document.getElementById('quote-form').addEventListener('submit', e => {
                e.preventDefault();
                const name = document.getElementById('q-name').value.trim();
                const phone = document.getElementById('q-phone').value.trim();
                const car = document.getElementById('q-car').value.trim();
                const service = document.getElementById('q-service').value;
                const feedback = document.getElementById('quote-feedback');

                feedback.textContent = `Đã tiếp nhận yêu cầu báo giá (${service}${car ? ' - ' + car : ''}) của anh/chị ${name}. Phương Auto sẽ gọi lại số ${phone} trong ít phút!`;
                feedback.classList.remove('hidden');
                e.target.reset();
                showToast('Gửi yêu cầu báo giá thành công!');
            });

            // Đóng Modal chung
            document.getElementById('close-common-modal').addEventListener('click', closeCommonModal);
            document.getElementById('common-modal').addEventListener('click', e => {
                if (e.target.id === 'common-modal') closeCommonModal();
            });
        });
    </script>
</body>
</html>
