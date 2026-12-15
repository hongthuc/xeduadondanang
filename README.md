<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
    <title>Xe Đưa Đón Sân Bay Đà Nẵng - Hội An | Thuê Xe Tự Lái &amp; Có Tài Xế - xeduadondanang.com</title>
    <meta name="description" content="Dịch vụ xe đưa đón sân bay Đà Nẵng - Hội An, thuê xe tự lái 4-5-7 chỗ, xe điện VinFast, thuê xe có tài xế 4-7-16-29 chỗ và Limousine uy tín tại Đà Nẵng. Hotline: 0766.626.086.">

    <!-- Thumbnail & Favicon sử dụng Logo trang web khi chia sẻ link -->
    <link rel="icon" type="image/png" href="https://lh3.googleusercontent.com/d/1NjrQYfnwDovPFiNKkZNwOUQu3jDzxONz">
    <meta property="og:type" content="website">
    <meta property="og:url" content="https://xeduadondanang.com/">
    <meta property="og:title" content="Xe Đưa Đón Sân Bay Đà Nẵng - Hội An | xeduadondanang.com">
    <meta property="og:description" content="Đưa đón sân bay Đà Nẵng - Hội An 24/7, cho thuê xe tự lái đời mới, xe điện VinFast &amp; xe du lịch có tài xế giá tốt. Hotline: 0766.626.086.">
    <meta property="og:image" content="https://lh3.googleusercontent.com/d/1NjrQYfnwDovPFiNKkZNwOUQu3jDzxONz">
    <meta property="og:image:secure_url" content="https://lh3.googleusercontent.com/d/1NjrQYfnwDovPFiNKkZNwOUQu3jDzxONz">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:title" content="Xe Đưa Đón Sân Bay Đà Nẵng - Hội An | xeduadondanang.com">
    <meta name="twitter:description" content="Dịch vụ xe đưa đón sân bay Đà Nẵng - Hội An &amp; thuê xe tự lái chuyên nghiệp. Hotline: 0766.626.086.">
    <meta name="twitter:image" content="https://lh3.googleusercontent.com/d/1NjrQYfnwDovPFiNKkZNwOUQu3jDzxONz">

    <!-- Google Fonts: Inter chuẩn rõ nét tiếng Việt -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">

    <!-- Font Awesome 6 Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

    <!-- Tailwind CSS -->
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
                            primary: '#0B4A82',
                            dark: '#07345E',
                            light: '#EBF4FC',
                            accent: '#E87A14',
                            accentHover: '#CF680A',
                            sale: '#D92D20'
                        }
                    }
                }
            }
        }
    </script>

    <style>
        /* Cài đặt gốc chống tràn viền ngang, không lệch phải trên mọi thiết bị */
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
            background-color: #FFFFFF;
            color: #262626;
            scroll-behavior: smooth;
        }

        /* Chiều ngang giao diện máy tính = 98% màn hình, điện thoại gọn không tràn */
        .flatsome-container {
            width: 98%;
            max-width: 98%;
            margin-left: auto;
            margin-right: auto;
        }
        @media (max-width: 767px) {
            .flatsome-container {
                width: 100%;
                max-width: 100%;
                padding-left: 10px;
                padding-right: 10px;
            }
        }

        /* Định dạng menu 1 hàng gọn đẹp chuẩn Flatsome, không bẻ dòng tên danh mục */
        .nav-item-link {
            white-space: nowrap;
            display: inline-flex;
            align-items: center;
            gap: 4px;
            transition: color 0.2s ease, background-color 0.2s ease;
        }

        /* Dropdown menu máy tính */
        .nav-dropdown {
            opacity: 0;
            visibility: hidden;
            transform: translateY(6px);
            transition: opacity 0.18s ease, transform 0.18s ease, visibility 0.18s ease;
        }
        .nav-group:hover .nav-dropdown,
        .nav-group:focus-within .nav-dropdown {
            opacity: 1;
            visibility: visible;
            transform: translateY(0);
        }

        /* Banner chuẩn tỉ lệ: 1920x1000 trên máy tính, 300x250 trên điện thoại */
        .hero-banner-box {
            position: relative;
            width: 100%;
            aspect-ratio: 300 / 250;
            overflow: hidden;
            border-radius: 10px;
        }
        @media (min-width: 768px) {
            .hero-banner-box {
                aspect-ratio: 1920 / 1000;
                border-radius: 12px;
            }
        }

        .banner-slide {
            position: absolute;
            inset: 0;
            width: 100%;
            height: 100%;
            opacity: 0;
            pointer-events: none;
            transition: opacity 0.65s ease-in-out;
        }
        .banner-slide.active {
            opacity: 1;
            pointer-events: auto;
            z-index: 2;
        }

        /* Tiêu đề danh mục chuẩn Flatsome UX Builder */
        .flatsome-section-title {
            display: flex;
            align-items: center;
            justify-content: space-between;
            border-bottom: 2px solid #E5E7EB;
            margin-bottom: 14px;
            padding-bottom: 6px;
        }
        .flatsome-section-title h2 {
            position: relative;
            display: inline-block;
            margin: 0;
            padding-bottom: 6px;
            margin-bottom: -8px;
            border-bottom: 2px solid #0B4A82;
        }

        /* Thẻ sản phẩm Flatsome */
        .flatsome-product-card {
            background: #FFFFFF;
            border: 1px solid #ECECEC;
            border-radius: 8px;
            overflow: hidden;
            transition: box-shadow 0.25s ease, transform 0.25s ease;
            display: flex;
            flex-direction: column;
            height: 100%;
        }
        .flatsome-product-card:hover {
            box-shadow: 0 8px 22px rgba(11, 74, 130, 0.1);
            transform: translateY(-2px);
        }

        /* Badge % giảm giá góc trái trên chuẩn Flatsome */
        .flatsome-sale-badge {
            position: absolute;
            top: 8px;
            left: 8px;
            z-index: 10;
            background-color: #D92D20;
            color: #FFFFFF;
            font-weight: 700;
            font-size: 11px;
            line-height: 1;
            padding: 5px 7px;
            border-radius: 4px;
            letter-spacing: 0.2px;
        }

        /* Nút liên hệ nổi góc phải dưới */
        @keyframes softPulse {
            0% { box-shadow: 0 0 0 0 rgba(217, 45, 32, 0.45); }
            70% { box-shadow: 0 0 0 11px rgba(217, 45, 32, 0); }
            100% { box-shadow: 0 0 0 0 rgba(217, 45, 32, 0); }
        }
        .hotline-pulse {
            animation: softPulse 2s infinite;
        }

        /* Ẩn thanh cuộn phụ nhưng vẫn cuộn mượt cho bảng giá trên điện thoại */
        .clean-scroll::-webkit-scrollbar {
            height: 5px;
        }
        .clean-scroll::-webkit-scrollbar-thumb {
            background: #CBD5E1;
            border-radius: 9999px;
        }
    </style>
</head>
<body class="bg-white text-neutral-800 antialiased">

    <!-- ==================== HEADER CHUẨN FLATSOME (2 HÀNG, KHÔNG NÚT GỌI NGAY) ==================== -->
    <header id="site-header" class="sticky top-0 z-40 bg-white border-b border-gray-200 shadow-sm w-full">
        <!-- HÀNG TRÊN: Logo gọn nhỏ + Tìm kiếm + Giỏ hàng -->
        <div class="flatsome-container py-2 md:py-2.5">
            <div class="flex items-center justify-between gap-2 md:gap-4 w-full">
                <!-- Nút mở menu trên điện thoại -->
                <button type="button" id="mobileMenuBtn" aria-label="Mở danh mục"
                    class="md:hidden inline-flex items-center justify-center w-9 h-9 rounded-lg border border-gray-200 text-brand-primary hover:bg-brand-light flex-shrink-0">
                    <i class="fa-solid fa-bars text-base"></i>
                </button>

                <!-- Logo chỉnh gọn nhỏ lại -->
                <a href="#trang-chu" onclick="resetFilterAndGoTop()" class="flex items-center gap-2 flex-shrink-0 min-w-0">
                    <img id="siteLogoImg"
                        src="https://lh3.googleusercontent.com/d/1NjrQYfnwDovPFiNKkZNwOUQu3jDzxONz"
                        data-drive-id="1NjrQYfnwDovPFiNKkZNwOUQu3jDzxONz"
                        alt="Logo Xe Đưa Đón Sân Bay Đà Nẵng - Hội An"
                        onerror="handleDriveImgError(this, 'xeduadondanang.com')"
                        class="h-9 sm:h-10 md:h-11 w-auto max-w-[130px] sm:max-w-[160px] object-contain rounded">
                    <div class="hidden sm:flex flex-col leading-tight">
                        <span class="text-[13px] md:text-[14px] font-bold text-brand-primary tracking-tight whitespace-nowrap">xeduadondanang.com</span>
                        <span class="text-[10.5px] text-gray-500 whitespace-nowrap">Đưa đón Sân bay Đà Nẵng – Hội An</span>
                    </div>
                </a>

                <!-- Thanh tìm kiếm -->
                <div class="flex-1 max-w-xl mx-1 sm:mx-2 min-w-0">
                    <form id="headerSearchForm" onsubmit="handleSearchSubmit(event)" class="relative flex items-center w-full">
                        <input type="text" id="searchInput"
                            placeholder="Tìm xe Vios, CX5, VinFast, Hội An..."
                            class="w-full h-9 md:h-10 pl-3 pr-10 text-xs sm:text-sm bg-gray-50 border border-gray-300 rounded-full focus:outline-none focus:border-brand-primary focus:bg-white transition">
                        <button type="submit" aria-label="Tìm kiếm"
                            class="absolute right-1 top-1/2 -translate-y-1/2 w-7 h-7 md:w-8 md:h-8 rounded-full bg-brand-primary text-white hover:bg-brand-dark flex items-center justify-center transition">
                            <i class="fa-solid fa-magnifying-glass text-xs"></i>
                        </button>
                    </form>
                </div>

                <!-- Nút Giỏ hàng / Danh sách xe đã chọn -->
                <button type="button" onclick="toggleCartDrawer(true)" aria-label="Giỏ hàng đặt xe"
                    class="relative inline-flex items-center gap-1.5 px-2.5 sm:px-3.5 h-9 md:h-10 rounded-full border border-gray-200 hover:border-brand-primary hover:bg-brand-light text-brand-primary transition flex-shrink-0">
                    <i class="fa-solid fa-bag-shopping text-sm md:text-base"></i>
                    <span class="hidden sm:inline text-xs font-semibold whitespace-nowrap">Giỏ đặt xe</span>
                    <span id="cartCountBadge"
                        class="inline-flex items-center justify-center min-w-[18px] h-[18px] px-1 text-[10px] font-bold text-white bg-brand-accent rounded-full">0</span>
                </button>
            </div>
        </div>

        <!-- HÀNG DƯỚI: Thanh danh mục máy tính (1 hàng chữ nhỏ gọn, không bẻ dòng tên danh mục) -->
        <nav aria-label="Danh mục chính" class="hidden md:block bg-brand-primary text-white border-t border-brand-dark/20 w-full">
            <div class="flatsome-container">
                <ul class="flex flex-wrap items-center justify-center lg:justify-between gap-x-1 xl:gap-x-2 py-0 text-[11.5px] lg:text-[12.5px] font-semibold tracking-tight">
                    <li>
                        <a href="#trang-chu" onclick="filterCategory('all')" class="nav-item-link px-2.5 py-2.5 hover:bg-brand-dark rounded-t">
                            Trang chủ
                        </a>
                    </li>
                    <li>
                        <a href="#gioi-thieu" class="nav-item-link px-2.5 py-2.5 hover:bg-brand-dark rounded-t">
                            Giới thiệu
                        </a>
                    </li>

                    <!-- Dropdown: Thuê xe tự lái -->
                    <li class="relative nav-group">
                        <a href="#sec-tu-lai-4" class="nav-item-link px-2.5 py-2.5 hover:bg-brand-dark rounded-t">
                            Thuê xe tự lái <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
                        </a>
                        <div class="nav-dropdown absolute left-0 top-full w-64 bg-white text-gray-800 rounded-b-lg shadow-xl border border-gray-200 py-1.5 z-50">
                            <a href="#sec-tu-lai-4" onclick="scrollToSection('sec-tu-lai-4')" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand-primary">Thuê xe 4 chỗ tự lái</a>
                            <a href="#sec-tu-lai-5" onclick="scrollToSection('sec-tu-lai-5')" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand-primary">Thuê xe 5 chỗ tự lái</a>
                            <a href="#sec-tu-lai-7" onclick="scrollToSection('sec-tu-lai-7')" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand-primary">Thuê xe 7 chỗ tự lái</a>
                            <a href="#sec-xe-dien" onclick="scrollToSection('sec-xe-dien')" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand-primary">Thuê xe điện (VinFast VF5, VF6, VF7, VF8...)</a>
                            <a href="#loc-hop-so" onclick="filterTransmission('auto')" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand-primary border-t border-gray-100">Thuê xe số sàn / Số tự động</a>
                        </div>
                    </li>

                    <!-- Dropdown: Thuê xe có tài xế -->
                    <li class="relative nav-group">
                        <a href="#sec-co-tai" class="nav-item-link px-2.5 py-2.5 hover:bg-brand-dark rounded-t">
                            Thuê xe có tài xế <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
                        </a>
                        <div class="nav-dropdown absolute left-0 top-full w-56 bg-white text-gray-800 rounded-b-lg shadow-xl border border-gray-200 py-1.5 z-50">
                            <a href="#sec-co-tai" onclick="scrollToSection('sec-co-tai')" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand-primary">Thuê xe 4 chỗ có tài</a>
                            <a href="#sec-co-tai" onclick="scrollToSection('sec-co-tai')" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand-primary">Thuê xe 7 chỗ có tài</a>
                            <a href="#sec-co-tai" onclick="scrollToSection('sec-co-tai')" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand-primary">Thuê xe 16 chỗ</a>
                            <a href="#sec-co-tai" onclick="scrollToSection('sec-co-tai')" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand-primary">Thuê xe 29 chỗ</a>
                            <a href="#sec-co-tai" onclick="scrollToSection('sec-co-tai')" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand-primary">Thuê xe Limousine cao cấp</a>
                        </div>
                    </li>

                    <!-- Dropdown: Dịch vụ & Tuyến điểm -->
                    <li class="relative nav-group">
                        <a href="#sec-dich-vu" class="nav-item-link px-2.5 py-2.5 hover:bg-brand-dark rounded-t">
                            Dịch vụ &amp; Tuyến điểm <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
                        </a>
                        <div class="nav-dropdown absolute left-0 top-full w-64 bg-white text-gray-800 rounded-b-lg shadow-xl border border-gray-200 py-1.5 z-50">
                            <a href="#sec-dich-vu" onclick="scrollToSection('sec-dich-vu')" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand-primary">Đưa đón sân bay Đà Nẵng</a>
                            <a href="#sec-dich-vu" onclick="scrollToSection('sec-dich-vu')" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand-primary">Thuê xe đi Hội An – Cù Lao Chàm</a>
                            <a href="#sec-dich-vu" onclick="scrollToSection('sec-dich-vu')" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand-primary">Thuê xe đi Bà Nà Hills – Núi Thần Tài</a>
                            <a href="#sec-dich-vu" onclick="scrollToSection('sec-dich-vu')" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand-primary">Thuê xe đi Huế – Lăng Cô</a>
                            <a href="#sec-dich-vu" onclick="scrollToSection('sec-dich-vu')" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand-primary">Thuê xe cưới hỏi / Sự kiện</a>
                            <a href="#sec-dich-vu" onclick="scrollToSection('sec-dich-vu')" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand-primary">Thuê xe theo tháng</a>
                        </div>
                    </li>

                    <li>
                        <a href="#bang-gia" class="nav-item-link px-2.5 py-2.5 hover:bg-brand-dark rounded-t">
                            Bảng giá
                        </a>
                    </li>
                    <li>
                        <a href="#tin-tuc" class="nav-item-link px-2.5 py-2.5 hover:bg-brand-dark rounded-t">
                            Tin tức
                        </a>
                    </li>
                    <li>
                        <a href="#lien-he" class="nav-item-link px-2.5 py-2.5 hover:bg-brand-dark rounded-t">
                            Liên hệ
                        </a>
                    </li>
                </ul>
            </div>
        </nav>

        <!-- Thanh danh mục cuộn nhanh nhỏ gọn trên điện thoại -->
        <div class="md:hidden bg-brand-primary text-white px-2 py-1.5 overflow-x-auto clean-scroll">
            <div class="flex items-center gap-1.5 w-max text-[11px] font-medium">
                <a href="#sec-tu-lai-4" class="px-2.5 py-1 rounded bg-white/15 whitespace-nowrap">Xe 4 chỗ</a>
                <a href="#sec-tu-lai-5" class="px-2.5 py-1 rounded bg-white/15 whitespace-nowrap">Xe 5 chỗ</a>
                <a href="#sec-tu-lai-7" class="px-2.5 py-1 rounded bg-white/15 whitespace-nowrap">Xe 7 chỗ</a>
                <a href="#sec-xe-dien" class="px-2.5 py-1 rounded bg-white/15 whitespace-nowrap">Xe điện VinFast</a>
                <a href="#sec-co-tai" class="px-2.5 py-1 rounded bg-white/15 whitespace-nowrap">Xe có tài</a>
                <a href="#sec-dich-vu" class="px-2.5 py-1 rounded bg-white/15 whitespace-nowrap">Tuyến điểm</a>
                <a href="#bang-gia" class="px-2.5 py-1 rounded bg-white/15 whitespace-nowrap">Bảng giá</a>
                <a href="#tin-tuc" class="px-2.5 py-1 rounded bg-white/15 whitespace-nowrap">Tin tức</a>
            </div>
        </div>
    </header>

    <!-- ==================== MOBILE DRAWER MENU ==================== -->
    <div id="mobileMenuOverlay" class="fixed inset-0 bg-black/50 z-50 hidden" onclick="toggleMobileMenu(false)"></div>
    <aside id="mobileMenuDrawer" class="fixed top-0 left-0 bottom-0 w-[82%] max-w-[320px] bg-white z-50 transform -translate-x-full transition-transform duration-300 flex flex-col shadow-2xl">
        <div class="flex items-center justify-between px-4 py-3 border-b border-gray-200 bg-brand-primary text-white">
            <span class="font-bold text-sm">DANH MỤC DỊCH VỤ</span>
            <button type="button" onclick="toggleMobileMenu(false)" aria-label="Đóng menu" class="w-8 h-8 rounded-full bg-white/15 flex items-center justify-center">
                <i class="fa-solid fa-xmark"></i>
            </button>
        </div>
        <div class="flex-1 overflow-y-auto divide-y divide-gray-100 text-sm">
            <a href="#trang-chu" onclick="toggleMobileMenu(false); filterCategory('all')" class="block px-4 py-3 font-semibold text-gray-800 hover:bg-brand-light">Trang chủ</a>
            <a href="#gioi-thieu" onclick="toggleMobileMenu(false)" class="block px-4 py-3 font-semibold text-gray-800 hover:bg-brand-light">Giới thiệu</a>

            <!-- Accordion Thuê xe tự lái -->
            <div>
                <button type="button" onclick="toggleSubmenu('mob-sub-1')" class="w-full flex items-center justify-between px-4 py-3 font-semibold text-gray-800 hover:bg-brand-light">
                    <span>Thuê xe tự lái</span>
                    <i class="fa-solid fa-chevron-down text-xs text-gray-400"></i>
                </button>
                <div id="mob-sub-1" class="hidden bg-gray-50 pl-6 pr-4 py-1 space-y-1 text-xs">
                    <a href="#sec-tu-lai-4" onclick="toggleMobileMenu(false)" class="block py-2 text-gray-700 hover:text-brand-primary">Thuê xe 4 chỗ tự lái</a>
                    <a href="#sec-tu-lai-5" onclick="toggleMobileMenu(false)" class="block py-2 text-gray-700 hover:text-brand-primary">Thuê xe 5 chỗ tự lái</a>
                    <a href="#sec-tu-lai-7" onclick="toggleMobileMenu(false)" class="block py-2 text-gray-700 hover:text-brand-primary">Thuê xe 7 chỗ tự lái</a>
                    <a href="#sec-xe-dien" onclick="toggleMobileMenu(false)" class="block py-2 text-gray-700 hover:text-brand-primary">Thuê xe điện (VinFast VF5, VF6, VF7, VF8...)</a>
                    <a href="#loc-hop-so" onclick="toggleMobileMenu(false); filterTransmission('all')" class="block py-2 text-gray-700 hover:text-brand-primary">Thuê xe số sàn / Số tự động</a>
                </div>
            </div>

            <!-- Accordion Thuê xe có tài xế -->
            <div>
                <button type="button" onclick="toggleSubmenu('mob-sub-2')" class="w-full flex items-center justify-between px-4 py-3 font-semibold text-gray-800 hover:bg-brand-light">
                    <span>Thuê xe có tài xế</span>
                    <i class="fa-solid fa-chevron-down text-xs text-gray-400"></i>
                </button>
                <div id="mob-sub-2" class="hidden bg-gray-50 pl-6 pr-4 py-1 space-y-1 text-xs">
                    <a href="#sec-co-tai" onclick="toggleMobileMenu(false)" class="block py-2 text-gray-700 hover:text-brand-primary">Thuê xe 4 chỗ có tài</a>
                    <a href="#sec-co-tai" onclick="toggleMobileMenu(false)" class="block py-2 text-gray-700 hover:text-brand-primary">Thuê xe 7 chỗ có tài</a>
                    <a href="#sec-co-tai" onclick="toggleMobileMenu(false)" class="block py-2 text-gray-700 hover:text-brand-primary">Thuê xe 16 chỗ</a>
                    <a href="#sec-co-tai" onclick="toggleMobileMenu(false)" class="block py-2 text-gray-700 hover:text-brand-primary">Thuê xe 29 chỗ</a>
                    <a href="#sec-co-tai" onclick="toggleMobileMenu(false)" class="block py-2 text-gray-700 hover:text-brand-primary">Thuê xe Limousine cao cấp</a>
                </div>
            </div>

            <!-- Accordion Dịch vụ & Tuyến điểm -->
            <div>
                <button type="button" onclick="toggleSubmenu('mob-sub-3')" class="w-full flex items-center justify-between px-4 py-3 font-semibold text-gray-800 hover:bg-brand-light">
                    <span>Dịch vụ &amp; Tuyến điểm</span>
                    <i class="fa-solid fa-chevron-down text-xs text-gray-400"></i>
                </button>
                <div id="mob-sub-3" class="hidden bg-gray-50 pl-6 pr-4 py-1 space-y-1 text-xs">
                    <a href="#sec-dich-vu" onclick="toggleMobileMenu(false)" class="block py-2 text-gray-700 hover:text-brand-primary">Đưa đón sân bay Đà Nẵng</a>
                    <a href="#sec-dich-vu" onclick="toggleMobileMenu(false)" class="block py-2 text-gray-700 hover:text-brand-primary">Thuê xe đi Hội An – Cù Lao Chàm</a>
                    <a href="#sec-dich-vu" onclick="toggleMobileMenu(false)" class="block py-2 text-gray-700 hover:text-brand-primary">Thuê xe đi Bà Nà Hills – Núi Thần Tài</a>
                    <a href="#sec-dich-vu" onclick="toggleMobileMenu(false)" class="block py-2 text-gray-700 hover:text-brand-primary">Thuê xe đi Huế – Lăng Cô</a>
                    <a href="#sec-dich-vu" onclick="toggleMobileMenu(false)" class="block py-2 text-gray-700 hover:text-brand-primary">Thuê xe cưới hỏi / Sự kiện</a>
                    <a href="#sec-dich-vu" onclick="toggleMobileMenu(false)" class="block py-2 text-gray-700 hover:text-brand-primary">Thuê xe theo tháng</a>
                </div>
            </div>

            <a href="#bang-gia" onclick="toggleMobileMenu(false)" class="block px-4 py-3 font-semibold text-gray-800 hover:bg-brand-light">Bảng giá</a>
            <a href="#tin-tuc" onclick="toggleMobileMenu(false)" class="block px-4 py-3 font-semibold text-gray-800 hover:bg-brand-light">Tin tức</a>
            <a href="#lien-he" onclick="toggleMobileMenu(false)" class="block px-4 py-3 font-semibold text-gray-800 hover:bg-brand-light">Liên hệ</a>
        </div>
        <div class="p-3 bg-gray-50 border-t border-gray-200 text-xs text-gray-600">
            <p class="font-semibold text-brand-primary">xeduadondanang.com</p>
            <p>Hotline: <a href="tel:0766626086" class="font-bold text-brand-accent">0766.626.086</a></p>
            <p>Địa chỉ: Đà Nẵng</p>
        </div>
    </aside>

    <!-- ==================== NỘI DUNG TRANG CHỦ ==================== -->
    <main id="trang-chu" class="w-full">

        <!-- 1. BANNER TỰ TRƯỢT 2 SLIDE (MÁY TÍNH 1920x1000 | ĐIỆN THOẠI 300x250 | TỰ TRƯỢT 3 GIÂY) -->
        <section class="flatsome-container pt-2.5 md:pt-3 pb-4 md:pb-6">
            <div id="heroSlider" class="hero-banner-box shadow-md bg-brand-dark select-none">

                <!-- SLIDE 1: Đưa đón sân bay Đà Nẵng - Hội An -->
                <div class="banner-slide active">
                    <!-- Ảnh nền thực tế có lớp phủ tối dịu giúp chữ sắc nét -->
                    <img src="https://lh3.googleusercontent.com/d/1SnBhKzZdwbnrtGXNhSKOnX9Ky9Br0NWs"
                        data-drive-id="1SnBhKzZdwbnrtGXNhSKOnX9Ky9Br0NWs"
                        alt="Xe đưa đón sân bay Đà Nẵng - Hội An"
                        onerror="handleDriveImgError(this, 'San Bay Da Nang - Hoi An')"
                        class="absolute inset-0 w-full h-full object-cover object-center">
                    <div class="absolute inset-0 bg-gradient-to-r from-[#062B4E]/95 via-[#0B4A82]/85 to-[#062B4E]/60"></div>

                    <!-- Nội dung căn lề an toàn cách xa viền ảnh banner trên cả Mobile 300x250 & PC 1920x1000 -->
                    <div class="relative z-10 w-full h-full flex items-center px-8 py-6 sm:px-12 md:px-20 lg:px-24">
                        <div class="w-full grid grid-cols-1 md:grid-cols-12 items-center gap-4 md:gap-8">
                            <div class="md:col-span-7 text-white space-y-2 sm:space-y-3 md:space-y-5">
                                <p class="text-[10px] sm:text-xs md:text-sm font-semibold uppercase tracking-wider text-amber-300">
                                    xeduadondanang.com • Phục vụ 24/7
                                </p>
                                <h1 class="text-[17px] sm:text-2xl md:text-4xl lg:text-5xl font-extrabold leading-tight tracking-tight">
                                    XE ĐƯA ĐÓN SÂN BAY<br>ĐÀ NẴNG – HỘI AN
                                </h1>
                                <p class="text-[11px] sm:text-sm md:text-lg text-blue-100 leading-relaxed max-w-xl">
                                    Đón trả tận sảnh sân bay, khách sạn &amp; resort. Xe đời mới 4 – 7 – 16 – 29 chỗ và Limousine, giá trọn gói chỉ từ 249.000đ.
                                </p>
                                <div class="flex flex-wrap items-center gap-2 pt-1 md:pt-2">
                                    <a href="#bao-gia-nhanh"
                                        class="inline-flex items-center gap-1.5 px-3.5 py-2 sm:px-5 sm:py-2.5 md:px-6 md:py-3 rounded-lg bg-brand-accent hover:bg-brand-accentHover text-white font-semibold text-[11px] sm:text-xs md:text-sm shadow transition">
                                        Đặt xe ngay <i class="fa-solid fa-arrow-right text-[10px]"></i>
                                    </a>
                                    <a href="#bang-gia"
                                        class="inline-flex items-center gap-1.5 px-3.5 py-2 sm:px-5 sm:py-2.5 md:px-6 md:py-3 rounded-lg bg-white/15 hover:bg-white/25 border border-white/40 text-white font-semibold text-[11px] sm:text-xs md:text-sm transition">
                                        Xem bảng giá
                                    </a>
                                </div>
                            </div>
                            <!-- Khung ảnh xe nổi bật trên máy tính (nằm gọn trong banner) -->
                            <div class="hidden md:flex md:col-span-5 justify-end">
                                <div class="w-full max-w-[440px] rounded-xl overflow-hidden border-2 border-white/25 shadow-2xl bg-white/10 backdrop-blur-sm p-2">
                                    <img src="https://lh3.googleusercontent.com/d/1tnW3k73HYwZY20JJuAXxEQSBAi0MPrcG"
                                        data-drive-id="1tnW3k73HYwZY20JJuAXxEQSBAi0MPrcG"
                                        alt="Xe Limousine đưa đón sân bay"
                                        onerror="handleDriveImgError(this, 'Limousine Da Nang')"
                                        class="w-full aspect-[16/10] object-cover rounded-lg">
                                    <div class="flex items-center justify-between px-2 pt-2 text-white text-xs">
                                        <span class="font-semibold">Đón đúng giờ • Không phát sinh</span>
                                        <span class="font-bold text-amber-300">0766.626.086</span>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- SLIDE 2: Thuê xe tự lái Đà Nẵng & Xe điện VinFast -->
                <div class="banner-slide">
                    <img src="https://lh3.googleusercontent.com/d/1mBsnEo1GJ5sDzZf4REQjSofNLbQvFBuo"
                        data-drive-id="1mBsnEo1GJ5sDzZf4REQjSofNLbQvFBuo"
                        alt="Thuê xe tự lái Đà Nẵng - Hội An"
                        onerror="handleDriveImgError(this, 'Thue Xe Tu Lai Da Nang')"
                        class="absolute inset-0 w-full h-full object-cover object-center">
                    <div class="absolute inset-0 bg-gradient-to-r from-[#092C4C]/95 via-[#0D467B]/85 to-[#092C4C]/60"></div>

                    <!-- Nội dung căn lề an toàn cách xa viền ảnh banner trên cả Mobile 300x250 & PC 1920x1000 -->
                    <div class="relative z-10 w-full h-full flex items-center px-8 py-6 sm:px-12 md:px-20 lg:px-24">
                        <div class="w-full grid grid-cols-1 md:grid-cols-12 items-center gap-4 md:gap-8">
                            <div class="md:col-span-7 text-white space-y-2 sm:space-y-3 md:space-y-5">
                                <p class="text-[10px] sm:text-xs md:text-sm font-semibold uppercase tracking-wider text-amber-300">
                                    Giao xe tận sân bay &amp; khách sạn
                                </p>
                                <h2 class="text-[17px] sm:text-2xl md:text-4xl lg:text-5xl font-extrabold leading-tight tracking-tight">
                                    THUÊ XE TỰ LÁI ĐÀ NẴNG<br>4 – 5 – 7 CHỖ &amp; VINFAST
                                </h2>
                                <p class="text-[11px] sm:text-sm md:text-lg text-blue-100 leading-relaxed max-w-xl">
                                    Đa dạng dòng xe Vios, Cerato, Mazda CX-5, Xpander, Carnival và xe điện VinFast VF5, VF6, VF7. Thủ tục nhanh, ưu đãi đến 18%.
                                </p>
                                <div class="flex flex-wrap items-center gap-2 pt-1 md:pt-2">
                                    <a href="#sec-tu-lai-4"
                                        class="inline-flex items-center gap-1.5 px-3.5 py-2 sm:px-5 sm:py-2.5 md:px-6 md:py-3 rounded-lg bg-brand-accent hover:bg-brand-accentHover text-white font-semibold text-[11px] sm:text-xs md:text-sm shadow transition">
                                        Xem các dòng xe <i class="fa-solid fa-car text-[11px]"></i>
                                    </a>
                                    <a href="#sec-xe-dien"
                                        class="inline-flex items-center gap-1.5 px-3.5 py-2 sm:px-5 sm:py-2.5 md:px-6 md:py-3 rounded-lg bg-white/15 hover:bg-white/25 border border-white/40 text-white font-semibold text-[11px] sm:text-xs md:text-sm transition">
                                        Xe điện VinFast
                                    </a>
                                </div>
                            </div>
                            <!-- Khung ảnh xe tự lái nổi bật trên máy tính -->
                            <div class="hidden md:flex md:col-span-5 justify-end">
                                <div class="w-full max-w-[440px] rounded-xl overflow-hidden border-2 border-white/25 shadow-2xl bg-white/10 backdrop-blur-sm p-2">
                                    <img src="https://lh3.googleusercontent.com/d/1F-GGDtgVIccfjCh0VXP_K5JWsL2w6WVM"
                                        data-drive-id="1F-GGDtgVIccfjCh0VXP_K5JWsL2w6WVM"
                                        alt="Xe điện VinFast VF7 tự lái Đà Nẵng"
                                        onerror="handleDriveImgError(this, 'VinFast VF7 Da Nang')"
                                        class="w-full aspect-[16/10] object-cover rounded-lg">
                                    <div class="flex items-center justify-between px-2 pt-2 text-white text-xs">
                                        <span class="font-semibold">Số sàn &amp; Số tự động • Xe sạch đẹp</span>
                                        <span class="font-bold text-amber-300">Chỉ từ 650K/ngày</span>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Nút điều hướng trượt banner -->
                <button type="button" onclick="prevSlide()" aria-label="Banner trước"
                    class="absolute left-2 md:left-4 top-1/2 -translate-y-1/2 z-20 w-7 h-7 md:w-10 md:h-10 rounded-full bg-black/30 hover:bg-black/55 text-white flex items-center justify-center transition">
                    <i class="fa-solid fa-chevron-left text-xs md:text-sm"></i>
                </button>
                <button type="button" onclick="nextSlide()" aria-label="Banner tiếp theo"
                    class="absolute right-2 md:right-4 top-1/2 -translate-y-1/2 z-20 w-7 h-7 md:w-10 md:h-10 rounded-full bg-black/30 hover:bg-black/55 text-white flex items-center justify-center transition">
                    <i class="fa-solid fa-chevron-right text-xs md:text-sm"></i>
                </button>

                <!-- Dấu chấm chỉ báo slide -->
                <div class="absolute bottom-2.5 md:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
                    <button type="button" onclick="goToSlide(0)" id="dot-0" aria-label="Slide 1"
                        class="w-6 h-1.5 rounded-full bg-brand-accent transition-all"></button>
                    <button type="button" onclick="goToSlide(1)" id="dot-1" aria-label="Slide 2"
                        class="w-2.5 h-1.5 rounded-full bg-white/60 hover:bg-white transition-all"></button>
                </div>
            </div>
        </section>

        <!-- KHU VỰC KẾT QUẢ TÌM KIẾM (CHỈ HIỆN KHI NGƯỜI DÙNG TÌM KIẾM HOẶC LỌC HỘP SỐ) -->
        <section id="searchResultSection" class="flatsome-container pb-6 hidden">
            <div class="flatsome-section-title">
                <h2 id="searchResultTitle" class="text-[13px] sm:text-[14px] md:text-[15px] font-bold uppercase text-brand-primary">
                    KẾT QUẢ TÌM KIẾM
                </h2>
                <button type="button" onclick="clearSearchAndFilter()" class="text-xs font-semibold text-brand-accent hover:underline">
                    Xem tất cả sản phẩm
                </button>
            </div>
            <div id="searchResultGrid" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
        </section>

        <!-- 2. GIỚI THIỆU NGẮN GỌN CHUẨN FLATSOME -->
        <section id="gioi-thieu" class="flatsome-container py-3 md:py-5">
            <div class="bg-gray-50 border border-gray-200 rounded-xl p-4 sm:p-6">
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-4 md:gap-6 items-center">
                    <div class="lg:col-span-8 space-y-2">
                        <h2 class="text-sm sm:text-base md:text-lg font-bold text-brand-primary uppercase">
                            Giới thiệu dịch vụ Xe Đưa Đón Sân Bay Đà Nẵng – Hội An
                        </h2>
                        <p class="text-xs sm:text-[13.5px] text-gray-600 leading-relaxed">
                            <strong>xeduadondanang.com</strong> chuyên cung cấp dịch vụ xe đưa đón sân bay Đà Nẵng đi Hội An, Bà Nà Hills, Huế, Cù Lao Chàm và cho thuê xe ô tô tự lái (4 chỗ, 5 chỗ, 7 chỗ, xe điện VinFast) cùng xe có tài xế từ 4 đến 29 chỗ và Limousine cao cấp. Toàn bộ xe đều là đời mới, bảo dưỡng định kỳ, vệ sinh sạch sẽ và báo giá minh bạch trọn gói.
                        </p>
                    </div>
                    <div class="lg:col-span-4 grid grid-cols-2 gap-2.5 text-center">
                        <div class="bg-white border border-gray-200 rounded-lg p-3">
                            <div class="text-base md:text-lg font-extrabold text-brand-primary">24/7</div>
                            <div class="text-[11px] text-gray-600">Đón trả sân bay đúng giờ</div>
                        </div>
                        <div class="bg-white border border-gray-200 rounded-lg p-3">
                            <div class="text-base md:text-lg font-extrabold text-brand-accent">100%</div>
                            <div class="text-[11px] text-gray-600">Xe đời mới, không phí ẩn</div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- BỘ LỌC NHANH HỘP SỐ (THUÊ XE SỐ SÀN / SỐ TỰ ĐỘNG) -->
        <section id="loc-hop-so" class="flatsome-container py-2">
            <div class="flex flex-wrap items-center justify-between gap-2 bg-white border border-gray-200 rounded-lg px-3 py-2">
                <span class="text-xs font-semibold text-gray-700">Lọc nhanh thuê xe tự lái:</span>
                <div class="flex flex-wrap items-center gap-1.5 text-[11.5px]">
                    <button type="button" onclick="filterTransmission('all')" id="btn-trans-all"
                        class="trans-btn px-3 py-1 rounded-full bg-brand-primary text-white font-medium transition">Tất cả dòng xe</button>
                    <button type="button" onclick="filterTransmission('auto')" id="btn-trans-auto"
                        class="trans-btn px-3 py-1 rounded-full bg-gray-100 text-gray-700 hover:bg-brand-light hover:text-brand-primary font-medium transition">Số tự động (AT)</button>
                    <button type="button" onclick="filterTransmission('manual')" id="btn-trans-manual"
                        class="trans-btn px-3 py-1 rounded-full bg-gray-100 text-gray-700 hover:bg-brand-light hover:text-brand-primary font-medium transition">Số sàn (MT)</button>
                    <button type="button" onclick="filterTransmission('ev')" id="btn-trans-ev"
                        class="trans-btn px-3 py-1 rounded-full bg-gray-100 text-gray-700 hover:bg-brand-light hover:text-brand-primary font-medium transition">Xe điện VinFast</button>
                </div>
            </div>
        </section>

        <!-- ==================== CÁC DANH MỤC SẢN PHẨM CHUẨN FLATSOME ==================== -->
        <div id="catalogContainer" class="space-y-6 md:space-y-8 py-3">

            <!-- DANH MỤC 1: THUÊ XE 4 CHỖ TỰ LÁI -->
            <section id="sec-tu-lai-4" class="flatsome-container">
                <div class="flatsome-section-title">
                    <h2 class="text-[13px] sm:text-[14px] md:text-[15px] font-bold uppercase text-brand-primary">
                        Thuê xe 4 chỗ tự lái
                    </h2>
                    <a href="#bao-gia-nhanh" class="text-[11.5px] sm:text-xs font-medium text-gray-500 hover:text-brand-primary whitespace-nowrap">
                        Đặt xe nhanh <i class="fa-solid fa-angle-right"></i>
                    </a>
                </div>
                <div id="grid-tu-lai-4" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
            </section>

            <!-- DANH MỤC 2: THUÊ XE 5 CHỖ TỰ LÁI -->
            <section id="sec-tu-lai-5" class="flatsome-container">
                <div class="flatsome-section-title">
                    <h2 class="text-[13px] sm:text-[14px] md:text-[15px] font-bold uppercase text-brand-primary">
                        Thuê xe 5 chỗ tự lái
                    </h2>
                    <a href="#bao-gia-nhanh" class="text-[11.5px] sm:text-xs font-medium text-gray-500 hover:text-brand-primary whitespace-nowrap">
                        Đặt xe nhanh <i class="fa-solid fa-angle-right"></i>
                    </a>
                </div>
                <div id="grid-tu-lai-5" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
            </section>

            <!-- DANH MỤC 3: THUÊ XE 7 CHỖ TỰ LÁI -->
            <section id="sec-tu-lai-7" class="flatsome-container">
                <div class="flatsome-section-title">
                    <h2 class="text-[13px] sm:text-[14px] md:text-[15px] font-bold uppercase text-brand-primary">
                        Thuê xe 7 chỗ tự lái
                    </h2>
                    <a href="#bao-gia-nhanh" class="text-[11.5px] sm:text-xs font-medium text-gray-500 hover:text-brand-primary whitespace-nowrap">
                        Đặt xe nhanh <i class="fa-solid fa-angle-right"></i>
                    </a>
                </div>
                <div id="grid-tu-lai-7" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
            </section>

            <!-- DANH MỤC 4: THUÊ XE ĐIỆN VINFAST -->
            <section id="sec-xe-dien" class="flatsome-container">
                <div class="flatsome-section-title">
                    <h2 class="text-[13px] sm:text-[14px] md:text-[15px] font-bold uppercase text-brand-primary">
                        Thuê xe điện (VinFast VF5, VF6, VF7, VF8...)
                    </h2>
                    <a href="#bao-gia-nhanh" class="text-[11.5px] sm:text-xs font-medium text-gray-500 hover:text-brand-primary whitespace-nowrap">
                        Đặt xe nhanh <i class="fa-solid fa-angle-right"></i>
                    </a>
                </div>
                <div id="grid-xe-dien" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
            </section>

            <!-- DANH MỤC 5: THUÊ XE CÓ TÀI XẾ -->
            <section id="sec-co-tai" class="flatsome-container">
                <div class="flatsome-section-title">
                    <h2 class="text-[13px] sm:text-[14px] md:text-[15px] font-bold uppercase text-brand-primary">
                        Thuê xe có tài xế
                    </h2>
                    <a href="#bao-gia-nhanh" class="text-[11.5px] sm:text-xs font-medium text-gray-500 hover:text-brand-primary whitespace-nowrap">
                        Nhận báo giá <i class="fa-solid fa-angle-right"></i>
                    </a>
                </div>
                <div id="grid-co-tai" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
            </section>

            <!-- DANH MỤC 6: DỊCH VỤ & TUYẾN ĐIỂM -->
            <section id="sec-dich-vu" class="flatsome-container">
                <div class="flatsome-section-title">
                    <h2 class="text-[13px] sm:text-[14px] md:text-[15px] font-bold uppercase text-brand-primary">
                        Dịch vụ &amp; Tuyến điểm
                    </h2>
                    <a href="#bang-gia" class="text-[11.5px] sm:text-xs font-medium text-gray-500 hover:text-brand-primary whitespace-nowrap">
                        Xem bảng giá <i class="fa-solid fa-angle-right"></i>
                    </a>
                </div>
                <div id="grid-dich-vu" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
            </section>
        </div>

        <!-- ==================== BẢNG GIÁ THAM KHẢO ==================== -->
        <section id="bang-gia" class="flatsome-container py-6">
            <div class="flatsome-section-title">
                <h2 class="text-[13px] sm:text-[14px] md:text-[15px] font-bold uppercase text-brand-primary">
                    Bảng giá xe đưa đón sân bay Đà Nẵng – Hội An &amp; tuyến du lịch
                </h2>
            </div>

            <div class="bg-white border border-gray-200 rounded-xl overflow-hidden shadow-sm">
                <div class="overflow-x-auto clean-scroll w-full">
                    <table class="w-full text-left border-collapse min-w-[600px]">
                        <thead>
                            <tr class="bg-brand-primary text-white text-xs sm:text-[13px]">
                                <th class="py-3 px-4 font-semibold">Tuyến đường / Dịch vụ</th>
                                <th class="py-3 px-3 font-semibold text-center">Xe 4 chỗ</th>
                                <th class="py-3 px-3 font-semibold text-center">Xe 7 chỗ</th>
                                <th class="py-3 px-3 font-semibold text-center">Xe 16 chỗ</th>
                                <th class="py-3 px-3 font-semibold text-center">Đặt nhanh</th>
                            </tr>
                        </thead>
                        <tbody class="divide-y divide-gray-100 text-xs sm:text-[13px]">
                            <tr class="hover:bg-brand-light/40">
                                <td class="py-3 px-4 font-medium text-gray-800">Sân bay Đà Nẵng ⇄ Trung tâm Đà Nẵng</td>
                                <td class="py-3 px-3 text-center font-bold text-brand-sale">150.000₫</td>
                                <td class="py-3 px-3 text-center font-bold text-brand-sale">200.000₫</td>
                                <td class="py-3 px-3 text-center font-bold text-brand-sale">350.000₫</td>
                                <td class="py-3 px-3 text-center"><button type="button" onclick="quickSelectRoute('Sân bay Đà Nẵng - Trung tâm Đà Nẵng')" class="px-2.5 py-1 rounded bg-brand-primary text-white text-[11px] hover:bg-brand-dark">Đặt xe</button></td>
                            </tr>
                            <tr class="hover:bg-brand-light/40 bg-gray-50/60">
                                <td class="py-3 px-4 font-medium text-gray-800">Sân bay Đà Nẵng ⇄ Phố cổ Hội An (1 chiều)</td>
                                <td class="py-3 px-3 text-center font-bold text-brand-sale">250.000₫</td>
                                <td class="py-3 px-3 text-center font-bold text-brand-sale">320.000₫</td>
                                <td class="py-3 px-3 text-center font-bold text-brand-sale">450.000₫</td>
                                <td class="py-3 px-3 text-center"><button type="button" onclick="quickSelectRoute('Sân bay Đà Nẵng - Hội An')" class="px-2.5 py-1 rounded bg-brand-primary text-white text-[11px] hover:bg-brand-dark">Đặt xe</button></td>
                            </tr>
                            <tr class="hover:bg-brand-light/40">
                                <td class="py-3 px-4 font-medium text-gray-800">Đà Nẵng ⇄ Bà Nà Hills (1 chiều / 2 chiều)</td>
                                <td class="py-3 px-3 text-center font-bold text-brand-sale">350.000₫ / 600.000₫</td>
                                <td class="py-3 px-3 text-center font-bold text-brand-sale">420.000₫ / 750.000₫</td>
                                <td class="py-3 px-3 text-center font-bold text-brand-sale">650.000₫ / 1.150.000₫</td>
                                <td class="py-3 px-3 text-center"><button type="button" onclick="quickSelectRoute('Đà Nẵng - Bà Nà Hills')" class="px-2.5 py-1 rounded bg-brand-primary text-white text-[11px] hover:bg-brand-dark">Đặt xe</button></td>
                            </tr>
                            <tr class="hover:bg-brand-light/40 bg-gray-50/60">
                                <td class="py-3 px-4 font-medium text-gray-800">Đà Nẵng ⇄ Cù Lao Chàm (Cảng Cửa Đại)</td>
                                <td class="py-3 px-3 text-center font-bold text-brand-sale">280.000₫</td>
                                <td class="py-3 px-3 text-center font-bold text-brand-sale">350.000₫</td>
                                <td class="py-3 px-3 text-center font-bold text-brand-sale">500.000₫</td>
                                <td class="py-3 px-3 text-center"><button type="button" onclick="quickSelectRoute('Đà Nẵng - Cảng Cửa Đại / Cù Lao Chàm')" class="px-2.5 py-1 rounded bg-brand-primary text-white text-[11px] hover:bg-brand-dark">Đặt xe</button></td>
                            </tr>
                            <tr class="hover:bg-brand-light/40">
                                <td class="py-3 px-4 font-medium text-gray-800">Đà Nẵng ⇄ Núi Thần Tài (2 chiều trong ngày)</td>
                                <td class="py-3 px-3 text-center font-bold text-brand-sale">650.000₫</td>
                                <td class="py-3 px-3 text-center font-bold text-brand-sale">790.000₫</td>
                                <td class="py-3 px-3 text-center font-bold text-brand-sale">1.200.000₫</td>
                                <td class="py-3 px-3 text-center"><button type="button" onclick="quickSelectRoute('Đà Nẵng - Núi Thần Tài')" class="px-2.5 py-1 rounded bg-brand-primary text-white text-[11px] hover:bg-brand-dark">Đặt xe</button></td>
                            </tr>
                            <tr class="hover:bg-brand-light/40 bg-gray-50/60">
                                <td class="py-3 px-4 font-medium text-gray-800">Đà Nẵng ⇄ Lăng Cô – TP. Huế (1 chiều)</td>
                                <td class="py-3 px-3 text-center font-bold text-brand-sale">990.000₫</td>
                                <td class="py-3 px-3 text-center font-bold text-brand-sale">1.150.000₫</td>
                                <td class="py-3 px-3 text-center font-bold text-brand-sale">1.650.000₫</td>
                                <td class="py-3 px-3 text-center"><button type="button" onclick="quickSelectRoute('Đà Nẵng - Huế / Lăng Cô')" class="px-2.5 py-1 rounded bg-brand-primary text-white text-[11px] hover:bg-brand-dark">Đặt xe</button></td>
                            </tr>
                        </tbody>
                    </table>
                </div>
                <div class="px-4 py-2.5 bg-gray-50 border-t border-gray-200 text-[11.5px] text-gray-500">
                    * Giá trên đã bao gồm xăng dầu, cầu đường, phí sân bay và lương tài xế. Liên hệ <strong class="text-brand-primary">0766.626.086</strong> để nhận ưu đãi khi đặt khứ hồi hoặc thuê nhiều ngày.
                </div>
            </div>
        </section>

        <!-- ==================== FORM YÊU CẦU & BÁO GIÁ TRANG CHỦ ==================== -->
        <section id="bao-gia-nhanh" class="flatsome-container py-6">
            <div class="bg-brand-light/70 border border-brand-primary/20 rounded-xl p-4 sm:p-6 md:p-8">
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">
                    <!-- Cột thông tin hỗ trợ -->
                    <div class="lg:col-span-5 space-y-3">
                        <h2 class="text-base sm:text-lg md:text-xl font-bold text-brand-primary uppercase">
                            Gửi yêu cầu đặt xe &amp; nhận báo giá nhanh
                        </h2>
                        <p class="text-xs sm:text-sm text-gray-600 leading-relaxed">
                            Quý khách vui lòng điền thông tin hành trình hoặc dòng xe muốn thuê. Đội ngũ điều hành <strong>xeduadondanang.com</strong> sẽ liên hệ xác nhận xe và gửi báo giá tốt nhất chỉ trong 3 phút.
                        </p>
                        <div class="space-y-2 pt-1 text-xs sm:text-sm text-gray-700">
                            <div class="flex items-center gap-2.5">
                                <span class="w-8 h-8 rounded-full bg-brand-primary text-white flex items-center justify-center flex-shrink-0">
                                    <i class="fa-solid fa-phone text-xs"></i>
                                </span>
                                <div>
                                    <div class="text-[11px] text-gray-500">Hotline / Zalo hỗ trợ 24/7</div>
                                    <a href="tel:0766626086" class="font-bold text-brand-primary hover:underline">0766.626.086</a>
                                </div>
                            </div>
                            <div class="flex items-center gap-2.5">
                                <span class="w-8 h-8 rounded-full bg-brand-accent text-white flex items-center justify-center flex-shrink-0">
                                    <i class="fa-solid fa-location-dot text-xs"></i>
                                </span>
                                <div>
                                    <div class="text-[11px] text-gray-500">Khu vực phục vụ chính</div>
                                    <div class="font-semibold text-gray-800">Đà Nẵng – Hội An – Bà Nà – Huế</div>
                                </div>
                            </div>
                            <div class="flex items-center gap-2.5">
                                <span class="w-8 h-8 rounded-full bg-emerald-600 text-white flex items-center justify-center flex-shrink-0">
                                    <i class="fa-solid fa-shield-halved text-xs"></i>
                                </span>
                                <div>
                                    <div class="text-[11px] text-gray-500">Cam kết dịch vụ</div>
                                    <div class="font-semibold text-gray-800">Đúng xe, đúng giờ, thanh toán linh hoạt</div>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Cột Form yêu cầu -->
                    <div class="lg:col-span-7 bg-white border border-gray-200 rounded-xl p-4 sm:p-5 shadow-sm">
                        <form id="quoteForm" onsubmit="handleQuoteSubmit(event)" class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                            <div>
                                <label for="qName" class="block text-xs font-semibold text-gray-700 mb-1">Họ và tên *</label>
                                <input id="qName" type="text" required placeholder="Nhập họ tên của bạn"
                                    class="w-full h-10 px-3 text-xs sm:text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-brand-primary">
                            </div>
                            <div>
                                <label for="qPhone" class="block text-xs font-semibold text-gray-700 mb-1">Số điện thoại / Zalo *</label>
                                <input id="qPhone" type="tel" required placeholder="VD: 0905 xxx xxx"
                                    class="w-full h-10 px-3 text-xs sm:text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-brand-primary">
                            </div>
                            <div>
                                <label for="qService" class="block text-xs font-semibold text-gray-700 mb-1">Dịch vụ / Dòng xe quan tâm</label>
                                <select id="qService" class="w-full h-10 px-3 text-xs sm:text-sm border border-gray-300 rounded-lg bg-white focus:outline-none focus:border-brand-primary">
                                    <option value="Đưa đón sân bay Đà Nẵng - Hội An">Đưa đón sân bay Đà Nẵng – Hội An</option>
                                    <option value="Thuê xe 4 chỗ tự lái">Thuê xe 4 chỗ tự lái</option>
                                    <option value="Thuê xe 5 chỗ tự lái">Thuê xe 5 chỗ tự lái</option>
                                    <option value="Thuê xe 7 chỗ tự lái">Thuê xe 7 chỗ tự lái</option>
                                    <option value="Thuê xe điện VinFast (VF5/VF6/VF7)">Thuê xe điện VinFast (VF5/VF6/VF7)</option>
                                    <option value="Thuê xe có tài xế (4-7-16-29 chỗ / Limousine)">Thuê xe có tài xế (4-7-16-29 chỗ / Limousine)</option>
                                    <option value="Thuê xe đi Bà Nà / Huế / Cưới hỏi / Theo tháng">Thuê xe đi Bà Nà / Huế / Cưới hỏi / Theo tháng</option>
                                </select>
                            </div>
                            <div>
                                <label for="qDate" class="block text-xs font-semibold text-gray-700 mb-1">Ngày giờ dự kiến</label>
                                <input id="qDate" type="datetime-local"
                                    class="w-full h-10 px-3 text-xs sm:text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-brand-primary">
                            </div>
                            <div class="sm:col-span-2">
                                <label for="qRoute" class="block text-xs font-semibold text-gray-700 mb-1">Điểm đón – Điểm trả / Ghi chú thêm</label>
                                <textarea id="qRoute" rows="2" placeholder="VD: Đón tại sảnh đến sân bay Đà Nẵng về khách sạn Hội An, 4 người lớn..."
                                    class="w-full p-3 text-xs sm:text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-brand-primary"></textarea>
                            </div>
                            <div class="sm:col-span-2 flex flex-wrap items-center justify-between gap-2 pt-1">
                                <button type="submit"
                                    class="w-full sm:w-auto px-6 py-2.5 rounded-lg bg-brand-accent hover:bg-brand-accentHover text-white font-semibold text-xs sm:text-sm shadow transition">
                                    <i class="fa-solid fa-paper-plane mr-1.5"></i> Gửi yêu cầu báo giá
                                </button>
                                <a href="https://zalo.me/0766626086" target="_blank" rel="noopener noreferrer"
                                    class="w-full sm:w-auto text-center px-5 py-2.5 rounded-lg bg-brand-primary hover:bg-brand-dark text-white font-semibold text-xs sm:text-sm transition">
                                    Nhắn Zalo: 0766.626.086
                                </a>
                            </div>
                        </form>
                    </div>
                </div>
            </div>
        </section>

        <!-- ==================== DANH MỤC CÁC BÀI VIẾT TRANG CHỦ (TIN TỨC) ==================== -->
        <section id="tin-tuc" class="flatsome-container py-6">
            <div class="flatsome-section-title">
                <h2 class="text-[13px] sm:text-[14px] md:text-[15px] font-bold uppercase text-brand-primary">
                    Tin tức &amp; Kinh nghiệm thuê xe Đà Nẵng – Hội An
                </h2>
                <a href="#tin-tuc" class="text-[11.5px] sm:text-xs font-medium text-gray-500 hover:text-brand-primary whitespace-nowrap">
                    Tất cả bài viết <i class="fa-solid fa-angle-right"></i>
                </a>
            </div>
            <div id="newsGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3.5 sm:gap-4"></div>
        </section>

        <!-- ==================== GOOGLE MAP & FANPAGE FACEBOOK TRÊN TRANG CHỦ ==================== -->
        <section id="lien-he" class="flatsome-container py-6">
            <div class="flatsome-section-title">
                <h2 class="text-[13px] sm:text-[14px] md:text-[15px] font-bold uppercase text-brand-primary">
                    Bản đồ chỉ đường &amp; Fanpage chính thức
                </h2>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-12 gap-4 md:gap-6">
                <!-- Cột trái: Google Map Đà Nẵng -->
                <div class="lg:col-span-7 bg-white border border-gray-200 rounded-xl overflow-hidden shadow-sm flex flex-col">
                    <div class="px-4 py-3 bg-gray-50 border-b border-gray-200 flex flex-wrap items-center justify-between gap-2">
                        <div class="flex items-center gap-2 text-xs sm:text-sm font-bold text-brand-primary">
                            <i class="fa-solid fa-map-location-dot text-brand-accent"></i>
                            <span>Bản đồ Google Map – Đà Nẵng</span>
                        </div>
                        <a href="https://maps.google.com/?q=San+bay+Quoc+te+Da+Nang,+Da+Nang" target="_blank" rel="noopener noreferrer"
                            class="text-xs font-semibold text-brand-primary hover:underline">
                            Mở Google Maps <i class="fa-solid fa-arrow-up-right-from-square text-[10px]"></i>
                        </a>
                    </div>
                    <div class="w-full h-[300px] sm:h-[340px] bg-gray-100 relative">
                        <iframe title="Bản đồ Xe đưa đón sân bay Đà Nẵng"
                            src="https://www.google.com/maps?q=S%C3%A2n%20bay%20Qu%E1%BB%91c%20t%E1%BA%BF%20%C4%90%C3%A0%20N%E1%BA%B5ng,%20%C4%90%C3%A0%20N%E1%BA%B5ng&output=embed"
                            class="w-full h-full border-0"
                            loading="lazy"
                            referrerpolicy="no-referrer-when-downgrade"></iframe>
                    </div>
                    <div class="px-4 py-2.5 text-xs text-gray-600 bg-white border-t border-gray-100 flex flex-wrap justify-between gap-2">
                        <span><i class="fa-solid fa-location-dot text-brand-primary mr-1"></i>Địa chỉ: TP. Đà Nẵng (Giao nhận xe tại Sân bay &amp; nội thành)</span>
                        <span><i class="fa-solid fa-phone text-brand-accent mr-1"></i>0766.626.086</span>
                    </div>
                </div>

                <!-- Cột phải: Fanpage Facebook ra ngoài trang chủ -->
                <div class="lg:col-span-5 bg-white border border-gray-200 rounded-xl overflow-hidden shadow-sm flex flex-col">
                    <div class="px-4 py-3 bg-gray-50 border-b border-gray-200 flex items-center justify-between gap-2">
                        <div class="flex items-center gap-2 text-xs sm:text-sm font-bold text-[#1877F2]">
                            <i class="fa-brands fa-facebook text-base"></i>
                            <span>Fanpage Facebook chính thức</span>
                        </div>
                        <a href="https://www.facebook.com/profile.php?id=100071950160610" target="_blank" rel="noopener noreferrer"
                            class="text-xs font-semibold text-[#1877F2] hover:underline">
                            Theo dõi trang
                        </a>
                    </div>

                    <!-- Khung thông tin Fanpage nổi bật + Plugin nhúng trực tiếp -->
                    <div class="p-3 bg-white flex-1 flex flex-col gap-3">
                        <a href="https://www.facebook.com/profile.php?id=100071950160610" target="_blank" rel="noopener noreferrer"
                            class="flex items-center gap-3 p-3 rounded-lg border border-blue-100 bg-blue-50/50 hover:bg-blue-50 transition">
                            <img src="https://lh3.googleusercontent.com/d/1NjrQYfnwDovPFiNKkZNwOUQu3jDzxONz"
                                data-drive-id="1NjrQYfnwDovPFiNKkZNwOUQu3jDzxONz"
                                alt="Fanpage Xe đưa đón sân bay Đà Nẵng Hội An"
                                onerror="handleDriveImgError(this, 'Fanpage')"
                                class="w-12 h-12 rounded-full object-contain bg-white border border-gray-200 p-1 flex-shrink-0">
                            <div class="min-w-0 flex-1">
                                <div class="text-xs sm:text-sm font-bold text-gray-900 truncate">Xe Đưa Đón Sân Bay Đà Nẵng – Hội An</div>
                                <div class="text-[11px] text-gray-600">Cập nhật xe đời mới &amp; ưu đãi mỗi ngày • 0766.626.086</div>
                            </div>
                            <span class="px-3 py-1.5 rounded-md bg-[#1877F2] text-white text-[11px] font-semibold whitespace-nowrap">
                                <i class="fa-brands fa-facebook-f mr-1"></i>Xem trang
                            </span>
                        </a>

                        <!-- Facebook Page Plugin Iframe -->
                        <div class="w-full h-[220px] sm:h-[245px] rounded-lg overflow-hidden border border-gray-100 bg-gray-50">
                            <iframe title="Fanpage Xe Đưa Đón Sân Bay Đà Nẵng - Hội An"
                                src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fprofile.php%3Fid%3D100071950160610&tabs=timeline&width=500&height=250&small_header=true&adapt_container_width=true&hide_cover=false&show_facepile=true"
                                class="w-full h-full border-0"
                                scrolling="no"
                                frameborder="0"
                                allowfullscreen="true"
                                allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share"></iframe>
                        </div>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <!-- ==================== FOOTER CHUẨN FLATSOME ==================== -->
    <footer class="bg-brand-dark text-blue-100 mt-6 w-full">
        <div class="flatsome-container py-8 md:py-10">
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6 text-xs sm:text-[13px]">
                <!-- Cột 1: Thông tin thương hiệu -->
                <div class="space-y-3">
                    <div class="inline-flex items-center gap-2 bg-white rounded-lg px-2.5 py-1.5">
                        <img src="https://lh3.googleusercontent.com/d/1NjrQYfnwDovPFiNKkZNwOUQu3jDzxONz"
                            data-drive-id="1NjrQYfnwDovPFiNKkZNwOUQu3jDzxONz"
                            alt="Logo xeduadondanang.com"
                            onerror="handleDriveImgError(this, 'xeduadondanang.com')"
                            class="h-8 w-auto object-contain">
                        <span class="font-bold text-brand-primary text-xs">xeduadondanang.com</span>
                    </div>
                    <p class="text-blue-100/90 leading-relaxed">
                        Đơn vị chuyên dịch vụ xe đưa đón sân bay Đà Nẵng – Hội An, thuê xe tự lái đời mới và thuê xe du lịch có tài xế uy tín, giá tốt tại Đà Nẵng.
                    </p>
                    <ul class="space-y-1.5">
                        <li><i class="fa-solid fa-location-dot text-amber-400 mr-2"></i>Địa chỉ: TP. Đà Nẵng</li>
                        <li><i class="fa-solid fa-phone text-amber-400 mr-2"></i>Hotline / Zalo: <a href="tel:0766626086" class="font-bold text-white hover:underline">0766.626.086</a></li>
                        <li><i class="fa-solid fa-globe text-amber-400 mr-2"></i>Website: xeduadondanang.com</li>
                    </ul>
                </div>

                <!-- Cột 2: Thuê xe tự lái -->
                <div class="space-y-2.5">
                    <h3 class="text-sm font-bold text-white uppercase border-b border-white/15 pb-1.5">Thuê xe tự lái</h3>
                    <ul class="space-y-1.5">
                        <li><a href="#sec-tu-lai-4" class="hover:text-amber-300 transition">Thuê xe 4 chỗ tự lái</a></li>
                        <li><a href="#sec-tu-lai-5" class="hover:text-amber-300 transition">Thuê xe 5 chỗ tự lái</a></li>
                        <li><a href="#sec-tu-lai-7" class="hover:text-amber-300 transition">Thuê xe 7 chỗ tự lái</a></li>
                        <li><a href="#sec-xe-dien" class="hover:text-amber-300 transition">Thuê xe điện VinFast (VF5, VF6, VF7)</a></li>
                        <li><a href="#loc-hop-so" class="hover:text-amber-300 transition">Thuê xe số sàn / Số tự động</a></li>
                    </ul>
                </div>

                <!-- Cột 3: Dịch vụ & Tuyến điểm -->
                <div class="space-y-2.5">
                    <h3 class="text-sm font-bold text-white uppercase border-b border-white/15 pb-1.5">Dịch vụ &amp; Tuyến điểm</h3>
                    <ul class="space-y-1.5">
                        <li><a href="#sec-dich-vu" class="hover:text-amber-300 transition">Đưa đón sân bay Đà Nẵng</a></li>
                        <li><a href="#sec-dich-vu" class="hover:text-amber-300 transition">Thuê xe đi Hội An – Cù Lao Chàm</a></li>
                        <li><a href="#sec-dich-vu" class="hover:text-amber-300 transition">Thuê xe đi Bà Nà Hills – Núi Thần Tài</a></li>
                        <li><a href="#sec-dich-vu" class="hover:text-amber-300 transition">Thuê xe đi Huế – Lăng Cô</a></li>
                        <li><a href="#sec-dich-vu" class="hover:text-amber-300 transition">Thuê xe cưới hỏi / Sự kiện &amp; Theo tháng</a></li>
                    </ul>
                </div>

                <!-- Cột 4: Hỗ trợ khách hàng -->
                <div class="space-y-2.5">
                    <h3 class="text-sm font-bold text-white uppercase border-b border-white/15 pb-1.5">Hỗ trợ khách hàng</h3>
                    <ul class="space-y-1.5">
                        <li><a href="#bang-gia" class="hover:text-amber-300 transition">Bảng giá thuê xe công khai</a></li>
                        <li><a href="#bao-gia-nhanh" class="hover:text-amber-300 transition">Gửi yêu cầu báo giá trực tuyến</a></li>
                        <li><a href="#tin-tuc" class="hover:text-amber-300 transition">Kinh nghiệm du lịch Đà Nẵng – Hội An</a></li>
                        <li><a href="https://www.facebook.com/profile.php?id=100071950160610" target="_blank" rel="noopener noreferrer" class="hover:text-amber-300 transition">Fanpage Facebook chính thức</a></li>
                        <li><a href="https://zalo.me/0766626086" target="_blank" rel="noopener noreferrer" class="hover:text-amber-300 transition">Tư vấn nhanh qua Zalo</a></li>
                    </ul>
                </div>
            </div>
        </div>
        <div class="border-t border-white/10 py-3.5 text-center text-[11.5px] text-blue-200/80 px-3">
            © 2026 <strong>xeduadondanang.com</strong> – Xe đưa đón sân bay Đà Nẵng – Hội An. Hotline: 0766.626.086.
        </div>
    </footer>

    <!-- ==================== NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE ==================== -->
    <div class="fixed right-3 bottom-4 md:right-5 md:bottom-6 z-40 flex flex-col items-end gap-2.5">
        <!-- Nút Facebook -->
        <a href="https://www.facebook.com/profile.php?id=100071950160610" target="_blank" rel="noopener noreferrer"
            aria-label="Fanpage Facebook"
            class="group flex items-center gap-2 bg-[#1877F2] hover:bg-[#1464CC] text-white rounded-full p-2.5 md:px-3.5 md:py-2.5 shadow-lg transition">
            <i class="fa-brands fa-facebook-messenger text-lg md:text-base w-5 text-center"></i>
            <span class="hidden md:inline text-xs font-semibold whitespace-nowrap">Facebook</span>
        </a>

        <!-- Nút Zalo -->
        <a href="https://zalo.me/0766626086" target="_blank" rel="noopener noreferrer"
            aria-label="Nhắn tin Zalo 0766.626.086"
            class="group flex items-center gap-2 bg-[#0068FF] hover:bg-[#0055D4] text-white rounded-full p-2.5 md:px-3.5 md:py-2.5 shadow-lg transition">
            <span class="font-extrabold text-[11px] leading-none w-5 h-5 flex items-center justify-center rounded-full bg-white text-[#0068FF]">Z</span>
            <span class="hidden md:inline text-xs font-semibold whitespace-nowrap">Zalo ngay</span>
        </a>

        <!-- Nút Hotline nổi bật -->
        <a href="tel:0766626086"
            aria-label="Gọi Hotline 0766.626.086"
            class="hotline-pulse flex items-center gap-2 bg-brand-sale hover:bg-red-700 text-white rounded-full p-2.5 md:px-4 md:py-2.5 shadow-lg transition">
            <i class="fa-solid fa-phone-volume text-base w-5 text-center"></i>
            <span class="hidden md:inline text-xs font-bold whitespace-nowrap">0766.626.086</span>
        </a>
    </div>

    <!-- ==================== NGĂN KÉO GIỎ ĐẶT XE (FLATSOME CART DRAWER) ==================== -->
    <div id="cartOverlay" class="fixed inset-0 bg-black/50 z-50 hidden" onclick="toggleCartDrawer(false)"></div>
    <aside id="cartDrawer" class="fixed top-0 right-0 bottom-0 w-[90%] max-w-[380px] bg-white z-50 transform translate-x-full transition-transform duration-300 flex flex-col shadow-2xl">
        <div class="flex items-center justify-between px-4 py-3.5 border-b border-gray-200 bg-brand-primary text-white">
            <span class="font-bold text-sm uppercase"><i class="fa-solid fa-bag-shopping mr-1.5"></i> Giỏ đặt xe của bạn</span>
            <button type="button" onclick="toggleCartDrawer(false)" aria-label="Đóng giỏ hàng" class="w-8 h-8 rounded-full bg-white/15 flex items-center justify-center">
                <i class="fa-solid fa-xmark"></i>
            </button>
        </div>
        <div id="cartItemsContainer" class="flex-1 overflow-y-auto p-4 space-y-3"></div>
        <div class="p-4 border-t border-gray-200 bg-gray-50 space-y-3">
            <div class="flex items-center justify-between text-sm">
                <span class="font-medium text-gray-600">Tạm tính:</span>
                <span id="cartTotalPrice" class="font-extrabold text-base text-brand-sale">0₫</span>
            </div>
            <button type="button" onclick="proceedToQuoteFromCart()"
                class="w-full py-2.5 rounded-lg bg-brand-accent hover:bg-brand-accentHover text-white font-semibold text-sm shadow transition">
                Gửi yêu cầu đặt các xe này
            </button>
        </div>
    </aside>

    <!-- ==================== MODAL CHI TIẾT SẢN PHẨM / BÀI VIẾT ==================== -->
    <div id="detailModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/60 p-3 sm:p-4" onclick="closeDetailModal(event)">
        <div class="bg-white rounded-xl max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl relative" onclick="event.stopPropagation()">
            <button type="button" onclick="closeDetailModal()" aria-label="Đóng"
                class="absolute top-3 right-3 z-10 w-8 h-8 rounded-full bg-gray-100 hover:bg-gray-200 text-gray-700 flex items-center justify-center">
                <i class="fa-solid fa-xmark"></i>
            </button>
            <div id="detailModalBody" class="p-4 sm:p-6"></div>
        </div>
    </div>

    <!-- ==================== THÔNG BÁO TOAST (THAY THẾ ALERT) ==================== -->
    <div id="toastBox" class="fixed top-20 left-1/2 -translate-x-1/2 z-[60] hidden max-w-[92%] sm:max-w-md bg-brand-dark text-white px-4 py-3 rounded-lg shadow-xl text-xs sm:text-sm font-medium items-center gap-2.5">
        <i class="fa-solid fa-circle-check text-amber-400 text-base"></i>
        <span id="toastMessage"></span>
    </div>

    <!-- ==================== JAVASCRIPT DỮ LIỆU & TƯƠNG TÁC ==================== -->
    <script>
        /**
         * Hàm hỗ trợ chuyển ID Google Drive sang link ảnh trực tiếp
         * Có cơ chế tự động chuyển link dự phòng khi lỗi tải ảnh
         */
        function getDriveImgUrl(fileId) {
            return `https://lh3.googleusercontent.com/d/${fileId}`;
        }

        function handleDriveImgError(imgEl, fallbackLabel) {
            try {
                const fileId = imgEl.getAttribute('data-drive-id');
                const attempt = parseInt(imgEl.getAttribute('data-attempt') || '0', 10);
                if (fileId && attempt === 0) {
                    imgEl.setAttribute('data-attempt', '1');
                    imgEl.src = `https://drive.google.com/thumbnail?id=${fileId}&sz=w800`;
                } else {
                    imgEl.onerror = null;
                    const safeText = encodeURIComponent(fallbackLabel || 'xeduadondanang.com');
                    imgEl.src = `https://placehold.co/600x450/0B4A82/FFFFFF?text=${safeText}`;
                }
            } catch (err) {
                imgEl.onerror = null;
            }
        }

        /**
         * Danh sách sản phẩm & dịch vụ chính xác theo danh mục và link Google Drive
         */
        const PRODUCTS = [
            // 1. Thuê xe 4 chỗ tự lái
            {
                id: 'vios-2021',
                name: 'XE VIOS 2021 AT',
                category: 'tu-lai-4',
                categoryLabel: 'Thuê xe 4 chỗ tự lái',
                transmission: 'auto',
                driveId: '14xXWz49UgEWOwJxd43GLGcGEwrRh4BT0',
                oldPrice: 750000,
                price: 650000,
                unit: '/ngày',
                desc: 'Toyota Vios 2021 số tự động, tiết kiệm nhiên liệu, nội thất sạch đẹp, giao nhận tận sân bay Đà Nẵng.'
            },
            {
                id: 'cerato-2020',
                name: 'XE KIA CERATO 2020 AT',
                category: 'tu-lai-4',
                categoryLabel: 'Thuê xe 4 chỗ tự lái',
                transmission: 'auto',
                driveId: '1pbsP_PiarV5TVkY5trlnJiRyFkIX3h1Y',
                oldPrice: 900000,
                price: 750000,
                unit: '/ngày',
                desc: 'Kia Cerato 2020 số tự động kiểu dáng thể thao, khoang hành khách rộng rãi, tiện nghi đầy đủ.'
            },
            {
                id: 'mazda3-2019',
                name: 'XE MAZDA 3 2019',
                category: 'tu-lai-4',
                categoryLabel: 'Thuê xe 4 chỗ tự lái',
                transmission: 'auto',
                driveId: '1MzMUewugbWgtpIxC9Q1ihW94fOtSRNng',
                oldPrice: 900000,
                price: 790000,
                unit: '/ngày',
                desc: 'Mazda 3 2019 thiết kế sang trọng, vận hành êm ái, phù hợp đi công tác hoặc du lịch Đà Nẵng – Hội An.'
            },
            {
                id: 'elantra-2020',
                name: 'XE ELANTRA 2020 AT',
                category: 'tu-lai-4',
                categoryLabel: 'Thuê xe 4 chỗ tự lái',
                transmission: 'auto',
                driveId: '18DlmfqGnpFtG_ZERSSJP2MOlbikl77K3',
                oldPrice: 850000,
                price: 750000,
                unit: '/ngày',
                desc: 'Hyundai Elantra 2020 AT vận hành đầm chắc, điều hòa mát sâu, có hỗ trợ bản số sàn theo yêu cầu.'
            },

            // 2. Thuê xe 5 chỗ tự lái
            {
                id: 'peugeot-3008-2020',
                name: 'XE PEUGEOT 3008 2020',
                category: 'tu-lai-5',
                categoryLabel: 'Thuê xe 5 chỗ tự lái',
                transmission: 'auto',
                driveId: '1Q6dkTG8q8Lnko3XUsP-bU3rPng6SpTLQ',
                oldPrice: 1350000,
                price: 1150000,
                unit: '/ngày',
                desc: 'SUV 5 chỗ phong cách châu Âu Peugeot 3008 2020, cửa sổ trời toàn cảnh, nội thất đẳng cấp.'
            },
            {
                id: 'cx5-2021',
                name: 'XE CX5 2021',
                category: 'tu-lai-5',
                categoryLabel: 'Thuê xe 5 chỗ tự lái',
                transmission: 'auto',
                driveId: '1cK8uMNucSxTTQaeBliWThdlksb9C5o05',
                oldPrice: 1200000,
                price: 1000000,
                unit: '/ngày',
                desc: 'Mazda CX-5 2021 gầm cao 5 chỗ mạnh mẽ, cốp rộng, lý tưởng cho gia đình khám phá Bà Nà – Huế.'
            },
            {
                id: 'cx3-2023',
                name: 'XE MAZDA CX-3 2023',
                category: 'tu-lai-5',
                categoryLabel: 'Thuê xe 5 chỗ tự lái',
                transmission: 'auto',
                driveId: '1-qLnSSZ4Obif_Cjs41p-En9J8fk1DbuQ',
                oldPrice: 1000000,
                price: 850000,
                unit: '/ngày',
                desc: 'Mazda CX-3 đời 2023 nhỏ gọn, linh hoạt trong phố, trang bị an toàn hiện đại và màn hình giải trí.'
            },
            {
                id: 'sonet-2023',
                name: 'XE KIA SONET 2023',
                category: 'tu-lai-5',
                categoryLabel: 'Thuê xe 5 chỗ tự lái',
                transmission: 'auto',
                driveId: '13ZyiJM83qbzBT9mOwodmVC_AAUNxHgca',
                oldPrice: 950000,
                price: 800000,
                unit: '/ngày',
                desc: 'Kia Sonet 2023 gầm cao năng động, lái nhẹ nhàng, tiết kiệm nhiên liệu cho hành trình Đà Nẵng – Hội An.'
            },

            // 3. Thuê xe 7 chỗ tự lái
            {
                id: 'sedona-2019',
                name: 'XE SEDONA 2019',
                category: 'tu-lai-7',
                categoryLabel: 'Thuê xe 7 chỗ tự lái',
                transmission: 'auto',
                driveId: '1tnAypPlTJxDZwj0P5VNeWtZkyU6Xu9eO',
                oldPrice: 1600000,
                price: 1350000,
                unit: '/ngày',
                desc: 'Kia Sedona 2019 MPV 7 chỗ siêu rộng, cửa lùa điện tiện lợi, ghế ngồi êm ái cho cả đại gia đình.'
            },
            {
                id: 'xpander-2022',
                name: 'XE XPANDER 2022 AT',
                category: 'tu-lai-7',
                categoryLabel: 'Thuê xe 7 chỗ tự lái',
                transmission: 'manual',
                driveId: '1PmmOfVbNBjzkqbVy5qDIDJy_EHn7Ow2B',
                oldPrice: 950000,
                price: 800000,
                unit: '/ngày',
                desc: 'Mitsubishi Xpander 2022 AT (có sẵn cả bản số sàn MT & số tự động AT), rộng rãi, tiết kiệm xăng.'
            },
            {
                id: 'carnival-2022',
                name: 'XE CARNIVAL 2022',
                category: 'tu-lai-7',
                categoryLabel: 'Thuê xe 7 chỗ tự lái',
                transmission: 'auto',
                driveId: '1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T',
                oldPrice: 2200000,
                price: 1850000,
                unit: '/ngày',
                desc: 'Kia Carnival 2022 hạng sang, nội thất rộng rãi chuẩn thương gia, phù hợp tiếp đối tác và gia đình.'
            },
            {
                id: 'sorento-2021',
                name: 'XE KIA SORENTO 2021',
                category: 'tu-lai-7',
                categoryLabel: 'Thuê xe 7 chỗ tự lái',
                transmission: 'auto',
                driveId: '1YeQwsXKH9qRmVim-4My7KwMqOKH_dCk1',
                oldPrice: 1400000,
                price: 1200000,
                unit: '/ngày',
                desc: 'Kia Sorento 2021 SUV 7 chỗ mạnh mẽ, khung gầm chắc chắn, chinh phục mượt mà các cung đường đèo miền Trung.'
            },

            // 4. Thuê xe điện VinFast
            {
                id: 'vinfast-vf5',
                name: 'Vinfast VF5',
                category: 'xe-dien',
                categoryLabel: 'Thuê xe điện VinFast',
                transmission: 'ev',
                driveId: '1QIbzrSaK5R9g0pjxLS4ODh466ilpAyYX',
                oldPrice: 850000,
                price: 700000,
                unit: '/ngày',
                desc: 'VinFast VF5 vận hành êm ái không mùi xăng, nhỏ gọn dễ di chuyển, chi phí tiết kiệm vượt trội.'
            },
            {
                id: 'vinfast-vf6',
                name: 'Vinfast VF6',
                category: 'xe-dien',
                categoryLabel: 'Thuê xe điện VinFast',
                transmission: 'ev',
                driveId: '1XJcAtgzDRNtcFhuFiBbc42Zcqf65HmMU',
                oldPrice: 1100000,
                price: 950000,
                unit: '/ngày',
                desc: 'VinFast VF6 SUV điện 5 chỗ thiết kế hiện đại, màn hình lớn thông minh, di chuyển mượt mà đi Hội An – Huế.'
            },
            {
                id: 'vinfast-vf7',
                name: 'Vinfast VF7',
                category: 'xe-dien',
                categoryLabel: 'Thuê xe điện VinFast',
                transmission: 'ev',
                driveId: '1F-GGDtgVIccfjCh0VXP_K5JWsL2w6WVM',
                oldPrice: 1400000,
                price: 1200000,
                unit: '/ngày',
                desc: 'VinFast VF7 phong cách tương lai, tăng tốc mạnh mẽ, trang bị trợ lái ADAS cao cấp và khoang lái rộng.'
            },

            // 5. Thuê xe có tài xế
            {
                id: 'co-tai-4',
                name: 'Thuê xe 4 chỗ có tài',
                category: 'co-tai',
                categoryLabel: 'Thuê xe có tài xế',
                transmission: 'driver',
                driveId: '1ScfkGZEfvkofHgw2faCRbAkRYPW4mIGq',
                oldPrice: 300000,
                price: 250000,
                unit: '/chuyến',
                desc: 'Xe 4 chỗ đời mới kèm tài xế lịch sự, thông thạo tuyến điểm Đà Nẵng – Hội An, đón trả tận nơi.'
            },
            {
                id: 'co-tai-7',
                name: 'Thuê xe 7 chỗ có tài',
                category: 'co-tai',
                categoryLabel: 'Thuê xe có tài xế',
                transmission: 'driver',
                driveId: '1xL1CMakh8_ojGMe1ALRkZAlotSNTEkD8',
                oldPrice: 380000,
                price: 320000,
                unit: '/chuyến',
                desc: 'Xe 7 chỗ rộng rãi kèm tài xế chuyên nghiệp, chứa nhiều hành lý cho nhóm gia đình từ 4-6 khách.'
            },
            {
                id: 'co-tai-16',
                name: 'Thuê xe 16 chỗ',
                category: 'co-tai',
                categoryLabel: 'Thuê xe có tài xế',
                transmission: 'driver',
                driveId: '1_m6E9-mPBG0fC9p8GBYhEqcUB7X1m5KP',
                oldPrice: 550000,
                price: 450000,
                unit: '/chuyến',
                desc: 'Ford Transit / Hyundai Solati 16 chỗ đời mới, máy lạnh mát sâu, phục vụ đoàn du lịch và công ty.'
            },
            {
                id: 'co-tai-29',
                name: 'Thuê xe 29 chỗ',
                category: 'co-tai',
                categoryLabel: 'Thuê xe có tài xế',
                transmission: 'driver',
                driveId: '1oSGMsYNQDx6es_sGUcQV41gmAyRBNp8A',
                oldPrice: 1100000,
                price: 950000,
                unit: '/chuyến',
                desc: 'Xe 29 chỗ Thaco / Samco đời mới, khoang hành lý rộng, lái xe giàu kinh nghiệm chạy tour miền Trung.'
            },
            {
                id: 'co-tai-limousine',
                name: 'Thuê xe Limousine cao cấp',
                category: 'co-tai',
                categoryLabel: 'Thuê xe có tài xế',
                transmission: 'driver',
                driveId: '1tnW3k73HYwZY20JJuAXxEQSBAi0MPrcG',
                oldPrice: 1600000,
                price: 1350000,
                unit: '/chuyến',
                desc: 'Dcar Limousine ghế massage hạng thương gia, wifi tốc độ cao, phục vụ khách VIP, đánh golf và resort.'
            },

            // 6. Dịch vụ & Tuyến điểm
            {
                id: 'dv-san-bay',
                name: 'Đưa đón sân bay Đà Nẵng',
                category: 'dich-vu',
                categoryLabel: 'Dịch vụ & Tuyến điểm',
                transmission: 'service',
                driveId: '1SnBhKzZdwbnrtGXNhSKOnX9Ky9Br0NWs',
                oldPrice: 200000,
                price: 150000,
                unit: '/lượt',
                desc: 'Đón trả tận sảnh ga nội địa và quốc tế sân bay Đà Nẵng 24/7, theo dõi giờ bay, không tính phí chờ.'
            },
            {
                id: 'dv-hoi-an',
                name: 'Thuê xe đi Hội An – Cù Lao Chàm',
                category: 'dich-vu',
                categoryLabel: 'Dịch vụ & Tuyến điểm',
                transmission: 'service',
                driveId: '1mBsnEo1GJ5sDzZf4REQjSofNLbQvFBuo',
                oldPrice: 320000,
                price: 250000,
                unit: '/lượt',
                desc: 'Xe riêng đưa đón Đà Nẵng – Phố cổ Hội An – Cảng Cửa Đại đi Cù Lao Chàm, hỗ trợ ghé Ngũ Hành Sơn.'
            },
            {
                id: 'dv-ba-na',
                name: 'Thuê xe đi Bà Nà Hills – Núi Thần Tài',
                category: 'dich-vu',
                categoryLabel: 'Dịch vụ & Tuyến điểm',
                transmission: 'service',
                driveId: '1FLQY6cEQNTEqy32RgJsAwLEr5A08sVe5',
                oldPrice: 420000,
                price: 350000,
                unit: '/lượt',
                desc: 'Đưa đón tận chân cáp treo Bà Nà Hills và công viên suối khoáng nóng Núi Thần Tài, giá trọn gói.'
            },
            {
                id: 'dv-hue',
                name: 'Thuê xe đi Huế – Lăng Cô',
                category: 'dich-vu',
                categoryLabel: 'Dịch vụ & Tuyến điểm',
                transmission: 'service',
                driveId: '1YCHMVQdFaqDyAZJUWhqXfW_c5vl-7Umy',
                oldPrice: 1200000,
                price: 990000,
                unit: '/lượt',
                desc: 'Tuyến Đà Nẵng đi Lăng Cô – TP. Huế qua đèo Hải Vân hoặc hầm Hải Vân, hỗ trợ dừng chụp ảnh cảnh đẹp.'
            },
            {
                id: 'dv-cuoi-hoi',
                name: 'Thuê xe cưới hỏi / Sự kiện',
                category: 'dich-vu',
                categoryLabel: 'Dịch vụ & Tuyến điểm',
                transmission: 'service',
                driveId: '1A-Gm6OCi-GjeytqOd3iiNXnswv2sbJkb',
                oldPrice: 1800000,
                price: 1500000,
                unit: '/ca',
                desc: 'Xe hoa cưới sang trọng và đoàn xe đưa đón họ hàng 4 – 29 chỗ, tài xế ăn mặc lịch sự, đúng giờ lành.'
            },
            {
                id: 'dv-theo-thang',
                name: 'Thuê xe theo tháng',
                category: 'dich-vu',
                categoryLabel: 'Dịch vụ & Tuyến điểm',
                transmission: 'service',
                driveId: '1y0rm3UBjqL_tj0WI89aBOHoZBh_wd9Xy',
                oldPrice: 14500000,
                price: 12500000,
                unit: '/tháng',
                desc: 'Hợp đồng thuê xe dài hạn theo tháng cho doanh nghiệp, chuyên gia, có xuất hóa đơn và bảo dưỡng trọn gói.'
            }
        ];

        /**
         * Danh mục bài viết trang chủ (Tin tức)
         */
        const NEWS_ARTICLES = [
            {
                id: 'news-1',
                title: 'Kinh nghiệm đặt xe đưa đón sân bay Đà Nẵng đi Hội An giá tốt, không phát sinh',
                date: '14/12/2026',
                driveId: '1SnBhKzZdwbnrtGXNhSKOnX9Ky9Br0NWs',
                excerpt: 'Hướng dẫn chọn loại xe 4 chỗ, 7 chỗ hay 16 chỗ phù hợp số hành lý và cách đặt trước để nhận giá trọn gói tiết kiệm đến 25%.',
                content: 'Khoảng cách từ Sân bay Quốc tế Đà Nẵng về trung tâm Phố cổ Hội An khoảng 28–30km, thời gian di chuyển từ 45 đến 55 phút. Để có chuyến đi thoải mái, bạn nên đặt trước xe riêng trọn gói theo chuyến thay vì bắt xe dọc đường. Tại xeduadondanang.com, tài xế theo dõi mã chuyến bay, đón tận sảnh ga T1/T2 và không phụ thu khi chuyến bay bị trễ.'
            },
            {
                id: 'news-2',
                title: 'Thủ tục thuê xe tự lái Đà Nẵng nhanh gọn cần chuẩn bị những giấy tờ gì?',
                date: '11/12/2026',
                driveId: '14xXWz49UgEWOwJxd43GLGcGEwrRh4BT0',
                excerpt: 'Tổng hợp giấy tờ cần thiết như CCCD gắn chip, bằng lái xe B1/B2 và kinh nghiệm kiểm tra xe trước khi nhận bàn giao.',
                content: 'Khi thuê xe tự lái tại Đà Nẵng, quý khách chỉ cần chuẩn bị CCCD/Hộ chiếu và Giấy phép lái xe hạng B1/B2 còn hiệu lực. Chúng tôi hỗ trợ giao nhận xe miễn phí tại sân bay hoặc khách sạn nội thành. Trước khi nhận xe, nhân viên sẽ cùng bạn kiểm tra ngoại thất, mức xăng/pin và ký biên bản bàn giao minh bạch.'
            },
            {
                id: 'news-3',
                title: 'Trải nghiệm thuê xe điện VinFast VF5, VF6, VF7 vi vu Đà Nẵng – Hội An',
                date: '08/12/2026',
                driveId: '1XJcAtgzDRNtcFhuFiBbc42Zcqf65HmMU',
                excerpt: 'Vì sao xe điện VinFast đang trở thành xu hướng thuê xe tự lái được yêu thích nhất tại Đà Nẵng nhờ độ êm và tiết kiệm chi phí?',
                content: 'Các dòng xe điện VinFast VF5, VF6, VF7 sở hữu hệ thống trạm sạc phủ kín khắp Đà Nẵng, Hội An và dọc tuyến đường biển Võ Nguyên Giáp. Xe chạy cực êm, không mùi nhiên liệu, rất phù hợp cho gia đình có trẻ nhỏ và người lớn tuổi.'
            },
            {
                id: 'news-4',
                title: 'Lịch trình gợi ý thuê xe 1 ngày đi Bà Nà Hills và Núi Thần Tài hợp lý nhất',
                date: '04/12/2026',
                driveId: '1FLQY6cEQNTEqy32RgJsAwLEr5A08sVe5',
                excerpt: 'Gợi ý khung giờ xuất phát, điểm ăn uống và cách đặt xe 2 chiều có tài xế đợi sẵn giúp gia đình vui chơi trọn vẹn.',
                content: 'Đặt xe riêng đi Bà Nà Hills hoặc Núi Thần Tài giúp gia đình hoàn toàn chủ động giờ xuất phát sớm tránh xếp hàng cáp treo. Tài xế của xeduadondanang.com phục vụ chu đáo, đợi sẵn tại bãi xe và đưa gia đình về tận khách sạn hoặc ghé ăn hải sản buổi tối.'
            }
        ];

        // Trạng thái giỏ đặt xe
        let cart = [];

        /**
         * Định dạng tiền tệ VNĐ chuẩn Flatsome
         */
        function formatVND(amount) {
            return Number(amount).toLocaleString('vi-VN') + '₫';
        }

        /**
         * Tính phần trăm giảm giá hiển thị góc trái trên
         */
        function calcDiscountPercent(oldPrice, price) {
            if (!oldPrice || oldPrice <= price) return 0;
            return Math.round(((oldPrice - price) / oldPrice) * 100);
        }

        /**
         * Tạo HTML cho 1 thẻ sản phẩm chuẩn Flatsome
         * Tên sản phẩm chữ nhỏ chuẩn Flatsome, không tràn viền, không mất chữ
         * Giá cũ gạch ngang + Giá mới đậm + Badge % giảm giá ở góc trái trên
         */
        function createProductCardHTML(item) {
            const discount = calcDiscountPercent(item.oldPrice, item.price);
            const safeName = item.name.replace(/'/g, "\\'");
            return `
                <article class="flatsome-product-card group">
                    <div class="relative w-full aspect-[4/3] bg-gray-100 overflow-hidden cursor-pointer" onclick="openProductDetail('${item.id}')">
                        ${discount > 0 ? `<span class="flatsome-sale-badge">-${discount}%</span>` : ''}
                        <img src="${getDriveImgUrl(item.driveId)}"
                            data-drive-id="${item.driveId}"
                            alt="${item.name}"
                            loading="lazy"
                            onerror="handleDriveImgError(this, '${safeName}')"
                            class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300">
                    </div>
                    <div class="p-2.5 sm:p-3 flex flex-col flex-1 justify-between gap-2">
                        <div>
                            <h3 onclick="openProductDetail('${item.id}')"
                                class="text-[12px] sm:text-[13px] font-medium text-gray-800 hover:text-brand-primary leading-[1.35] cursor-pointer break-words">
                                ${item.name}
                            </h3>
                            <div class="mt-1.5 flex flex-wrap items-baseline gap-x-1.5 gap-y-0.5">
                                <span class="text-[11px] sm:text-[12px] text-gray-400 line-through">${formatVND(item.oldPrice)}</span>
                                <span class="text-[12.5px] sm:text-[14px] font-bold text-brand-sale">${formatVND(item.price)}</span>
                                <span class="text-[10px] sm:text-[11px] text-gray-500">${item.unit}</span>
                            </div>
                        </div>
                        <div class="flex items-center gap-1.5 pt-1">
                            <button type="button" onclick="addToCart('${item.id}')"
                                class="flex-1 py-1.5 px-2 rounded bg-brand-primary hover:bg-brand-dark text-white text-[11px] sm:text-xs font-medium transition text-center whitespace-nowrap">
                                <i class="fa-solid fa-cart-plus mr-1"></i>Đặt xe
                            </button>
                            <button type="button" onclick="openProductDetail('${item.id}')"
                                aria-label="Xem chi tiết ${item.name}"
                                class="py-1.5 px-2.5 rounded border border-gray-200 hover:border-brand-primary text-gray-600 hover:text-brand-primary text-[11px] sm:text-xs transition">
                                Chi tiết
                            </button>
                        </div>
                    </div>
                </article>
            `;
        }

        /**
         * Render toàn bộ các danh mục sản phẩm trên trang chủ
         */
        function renderAllCategories() {
            const mapping = {
                'tu-lai-4': 'grid-tu-lai-4',
                'tu-lai-5': 'grid-tu-lai-5',
                'tu-lai-7': 'grid-tu-lai-7',
                'xe-dien': 'grid-xe-dien',
                'co-tai': 'grid-co-tai',
                'dich-vu': 'grid-dich-vu'
            };

            Object.keys(mapping).forEach(catKey => {
                const container = document.getElementById(mapping[catKey]);
                if (!container) return;
                const list = PRODUCTS.filter(p => p.category === catKey);
                container.innerHTML = list.map(createProductCardHTML).join('');
            });
        }

        /**
         * Render danh mục bài viết trang chủ
         */
        function renderNews() {
            const newsGrid = document.getElementById('newsGrid');
            if (!newsGrid) return;
            newsGrid.innerHTML = NEWS_ARTICLES.map(art => `
                <article onclick="openNewsModal('${art.id}')"
                    class="bg-white border border-gray-200 rounded-lg overflow-hidden hover:shadow-md transition cursor-pointer flex flex-col">
                    <div class="w-full aspect-[16/10] bg-gray-100 overflow-hidden">
                        <img src="${getDriveImgUrl(art.driveId)}"
                            data-drive-id="${art.driveId}"
                            alt="${art.title}"
                            loading="lazy"
                            onerror="handleDriveImgError(this, 'Tin tuc Da Nang')"
                            class="w-full h-full object-cover hover:scale-105 transition-transform duration-300">
                    </div>
                    <div class="p-3 flex flex-col flex-1 justify-between gap-2">
                        <div>
                            <div class="text-[11px] text-gray-400 mb-1"><i class="fa-regular fa-calendar mr-1"></i>${art.date}</div>
                            <h3 class="text-[13px] font-bold text-gray-800 hover:text-brand-primary leading-snug">
                                ${art.title}
                            </h3>
                            <p class="mt-1.5 text-xs text-gray-600 leading-relaxed line-clamp-2">
                                ${art.excerpt}
                            </p>
                        </div>
                        <span class="text-xs font-semibold text-brand-primary">Đọc tiếp <i class="fa-solid fa-angle-right text-[10px]"></i></span>
                    </div>
                </article>
            `).join('');
        }

        /* ==================== BANNER SLIDER TỰ TRƯỢT 3 GIÂY ==================== */
        let currentSlideIndex = 0;
        let sliderTimer = null;
        const totalSlides = 2;

        function showSlide(index) {
            const slides = document.querySelectorAll('.banner-slide');
            if (!slides.length) return;
            currentSlideIndex = (index + slides.length) % slides.length;
            slides.forEach((slide, idx) => {
                slide.classList.toggle('active', idx === currentSlideIndex);
            });
            for (let i = 0; i < totalSlides; i++) {
                const dot = document.getElementById(`dot-${i}`);
                if (dot) {
                    if (i === currentSlideIndex) {
                        dot.className = 'w-6 h-1.5 rounded-full bg-brand-accent transition-all';
                    } else {
                        dot.className = 'w-2.5 h-1.5 rounded-full bg-white/60 hover:bg-white transition-all';
                    }
                }
            }
        }

        function nextSlide() {
            showSlide(currentSlideIndex + 1);
            restartSliderTimer();
        }

        function prevSlide() {
            showSlide(currentSlideIndex - 1);
            restartSliderTimer();
        }

        function goToSlide(idx) {
            showSlide(idx);
            restartSliderTimer();
        }

        function restartSliderTimer() {
            if (sliderTimer) clearInterval(sliderTimer);
            sliderTimer = setInterval(() => {
                showSlide(currentSlideIndex + 1);
            }, 3000); // Tự trượt sau mỗi 3 giây
        }

        // Hỗ trợ vuốt cảm ứng trên điện thoại cho Banner
        function initBannerTouchSwipe() {
            const slider = document.getElementById('heroSlider');
            if (!slider) return;
            let startX = 0;
            slider.addEventListener('touchstart', (e) => {
                startX = e.changedTouches[0].screenX;
            }, { passive: true });
            slider.addEventListener('touchend', (e) => {
                const endX = e.changedTouches[0].screenX;
                const diff = startX - endX;
                if (Math.abs(diff) > 40) {
                    if (diff > 0) nextSlide();
                    else prevSlide();
                }
            }, { passive: true });
        }

        /* ==================== TÌM KIẾM & LỌC XE SỐ SÀN / SỐ TỰ ĐỘNG ==================== */
        function handleSearchSubmit(e) {
            e.preventDefault();
            const keyword = (document.getElementById('searchInput').value || '').trim().toLowerCase();
            if (!keyword) {
                clearSearchAndFilter();
                return;
            }
            const results = PRODUCTS.filter(p =>
                p.name.toLowerCase().includes(keyword) ||
                p.categoryLabel.toLowerCase().includes(keyword) ||
                p.desc.toLowerCase().includes(keyword)
            );
            showFilteredResults(`KẾT QUẢ TÌM KIẾM: "${keyword.toUpperCase()}" (${results.length})`, results);
        }

        function filterTransmission(type) {
            // Cập nhật nút active
            document.querySelectorAll('.trans-btn').forEach(btn => {
                btn.className = 'trans-btn px-3 py-1 rounded-full bg-gray-100 text-gray-700 hover:bg-brand-light hover:text-brand-primary font-medium transition';
            });
            const activeBtn = document.getElementById(`btn-trans-${type}`);
            if (activeBtn) {
                activeBtn.className = 'trans-btn px-3 py-1 rounded-full bg-brand-primary text-white font-medium transition';
            }

            if (type === 'all') {
                clearSearchAndFilter();
                return;
            }

            let list = [];
            let title = '';
            if (type === 'auto') {
                list = PRODUCTS.filter(p => p.transmission === 'auto' || p.id === 'xpander-2022');
                title = 'XE TỰ LÁI SỐ TỰ ĐỘNG (AT)';
            } else if (type === 'manual') {
                list = PRODUCTS.filter(p => p.transmission === 'manual' || p.id === 'vios-2021' || p.id === 'elantra-2020');
                title = 'XE TỰ LÁI CÓ BẢN SỐ SÀN (MT)';
            } else if (type === 'ev') {
                list = PRODUCTS.filter(p => p.transmission === 'ev');
                title = 'XE ĐIỆN VINFAST TỰ LÁI';
            }
            showFilteredResults(title, list);
        }

        function showFilteredResults(title, list) {
            const sec = document.getElementById('searchResultSection');
            const titleEl = document.getElementById('searchResultTitle');
            const grid = document.getElementById('searchResultGrid');
            if (!sec || !grid) return;

            titleEl.textContent = title;
            if (list.length === 0) {
                grid.innerHTML = `<div class="col-span-full py-8 text-center text-sm text-gray-500 bg-gray-50 rounded-lg border border-gray-200">
                    Không tìm thấy xe phù hợp. Vui lòng thử từ khóa khác hoặc gọi <strong>0766.626.086</strong> để được tư vấn trực tiếp.
                </div>`;
            } else {
                grid.innerHTML = list.map(createProductCardHTML).join('');
            }
            sec.classList.remove('hidden');
            sec.scrollIntoView({ behavior: 'smooth', block: 'start' });
        }

        function clearSearchAndFilter() {
            const input = document.getElementById('searchInput');
            if (input) input.value = '';
            const sec = document.getElementById('searchResultSection');
            if (sec) sec.classList.add('hidden');
        }

        function filterCategory(cat) {
            if (cat === 'all') {
                clearSearchAndFilter();
            }
        }

        function resetFilterAndGoTop() {
            clearSearchAndFilter();
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        function scrollToSection(id) {
            const el = document.getElementById(id);
            if (el) el.scrollIntoView({ behavior: 'smooth', block: 'start' });
        }

        /* ==================== GIỎ ĐẶT XE (CART DRAWER) ==================== */
        function addToCart(productId) {
            const item = PRODUCTS.find(p => p.id === productId);
            if (!item) return;
            const existing = cart.find(c => c.id === productId);
            if (existing) {
                existing.qty += 1;
            } else {
                cart.push({ ...item, qty: 1 });
            }
            updateCartUI();
            showToast(`Đã thêm "${item.name}" vào giỏ đặt xe!`);
        }

        function updateCartQty(productId, delta) {
            const idx = cart.findIndex(c => c.id === productId);
            if (idx === -1) return;
            cart[idx].qty += delta;
            if (cart[idx].qty <= 0) {
                cart.splice(idx, 1);
            }
            updateCartUI();
        }

        function updateCartUI() {
            const badge = document.getElementById('cartCountBadge');
            const container = document.getElementById('cartItemsContainer');
            const totalEl = document.getElementById('cartTotalPrice');

            const totalQty = cart.reduce((sum, item) => sum + item.qty, 0);
            const totalPrice = cart.reduce((sum, item) => sum + (item.price * item.qty), 0);

            if (badge) badge.textContent = totalQty;
            if (totalEl) totalEl.textContent = formatVND(totalPrice);

            if (!container) return;
            if (cart.length === 0) {
                container.innerHTML = `
                    <div class="text-center py-10 text-gray-500 space-y-2">
                        <i class="fa-solid fa-car-side text-3xl text-gray-300"></i>
                        <p class="text-xs sm:text-sm">Chưa có xe hoặc dịch vụ nào trong giỏ.</p>
                        <p class="text-[11px]">Hãy chọn dòng xe bạn muốn thuê để nhận báo giá nhanh!</p>
                    </div>
                `;
                return;
            }

            container.innerHTML = cart.map(item => `
                <div class="flex gap-3 p-2.5 rounded-lg border border-gray-200 bg-white">
                    <img src="${getDriveImgUrl(item.driveId)}" data-drive-id="${item.driveId}"
                        onerror="handleDriveImgError(this, '${item.name.replace(/'/g, "\\'")}')"
                        alt="${item.name}" class="w-16 h-12 rounded object-cover flex-shrink-0">
                    <div class="flex-1 min-w-0">
                        <div class="text-xs font-semibold text-gray-800 leading-snug break-words">${item.name}</div>
                        <div class="text-xs font-bold text-brand-sale mt-0.5">${formatVND(item.price)} <span class="font-normal text-gray-400">${item.unit}</span></div>
                        <div class="flex items-center gap-2 mt-1.5">
                            <button type="button" onclick="updateCartQty('${item.id}', -1)" class="w-6 h-6 rounded border border-gray-300 text-xs flex items-center justify-center hover:bg-gray-100">-</button>
                            <span class="text-xs font-semibold w-4 text-center">${item.qty}</span>
                            <button type="button" onclick="updateCartQty('${item.id}', 1)" class="w-6 h-6 rounded border border-gray-300 text-xs flex items-center justify-center hover:bg-gray-100">+</button>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        function toggleCartDrawer(open) {
            const drawer = document.getElementById('cartDrawer');
            const overlay = document.getElementById('cartOverlay');
            if (!drawer || !overlay) return;
            if (open) {
                overlay.classList.remove('hidden');
                drawer.classList.remove('translate-x-full');
            } else {
                overlay.classList.add('hidden');
                drawer.classList.add('translate-x-full');
            }
        }

        function proceedToQuoteFromCart() {
            toggleCartDrawer(false);
            const routeBox = document.getElementById('qRoute');
            if (cart.length > 0 && routeBox) {
                const summary = cart.map(c => `${c.name} (x${c.qty})`).join(', ');
                routeBox.value = `Cần đặt / báo giá: ${summary}`;
            }
            scrollToSection('bao-gia-nhanh');
            showToast('Đã điền danh sách xe vào form báo giá!');
        }

        /* ==================== MODAL CHI TIẾT XE & BÀI VIẾT ==================== */
        function openProductDetail(productId) {
            const item = PRODUCTS.find(p => p.id === productId);
            if (!item) return;
            const discount = calcDiscountPercent(item.oldPrice, item.price);
            const modalBody = document.getElementById('detailModalBody');
            modalBody.innerHTML = `
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 items-start">
                    <div class="relative rounded-lg overflow-hidden border border-gray-200 bg-gray-100 aspect-[4/3]">
                        ${discount > 0 ? `<span class="flatsome-sale-badge">-${discount}%</span>` : ''}
                        <img src="${getDriveImgUrl(item.driveId)}" data-drive-id="${item.driveId}"
                            onerror="handleDriveImgError(this, '${item.name.replace(/'/g, "\\'")}')"
                            alt="${item.name}" class="w-full h-full object-cover">
                    </div>
                    <div class="space-y-2.5">
                        <div class="text-[11px] font-semibold uppercase text-brand-primary">${item.categoryLabel}</div>
                        <h3 class="text-base sm:text-lg font-bold text-gray-900 leading-snug">${item.name}</h3>
                        <div class="flex items-baseline gap-2">
                            <span class="text-xs text-gray-400 line-through">${formatVND(item.oldPrice)}</span>
                            <span class="text-lg font-extrabold text-brand-sale">${formatVND(item.price)}</span>
                            <span class="text-xs text-gray-500">${item.unit}</span>
                        </div>
                        <p class="text-xs sm:text-[13px] text-gray-600 leading-relaxed">${item.desc}</p>
                        <ul class="text-xs text-gray-600 space-y-1 pt-1">
                            <li><i class="fa-solid fa-check text-emerald-600 mr-1.5"></i>Giao nhận tận nơi Sân bay Đà Nẵng &amp; nội thành</li>
                            <li><i class="fa-solid fa-check text-emerald-600 mr-1.5"></i>Xe vệ sinh sạch sẽ, kiểm tra kỹ thuật trước chuyến</li>
                            <li><i class="fa-solid fa-check text-emerald-600 mr-1.5"></i>Hỗ trợ 24/7 qua Hotline &amp; Zalo: 0766.626.086</li>
                        </ul>
                        <div class="flex flex-wrap gap-2 pt-2">
                            <button type="button" onclick="addToCart('${item.id}'); closeDetailModal();"
                                class="flex-1 py-2 px-3 rounded-lg bg-brand-primary hover:bg-brand-dark text-white font-semibold text-xs transition">
                                <i class="fa-solid fa-cart-plus mr-1"></i> Thêm vào giỏ đặt xe
                            </button>
                            <button type="button" onclick="quickBookItem('${item.name.replace(/'/g, "\\'")}')"
                                class="flex-1 py-2 px-3 rounded-lg bg-brand-accent hover:bg-brand-accentHover text-white font-semibold text-xs transition">
                                Nhận báo giá ngay
                            </button>
                        </div>
                    </div>
                </div>
            `;
            openModalBox();
        }

        function openNewsModal(articleId) {
            const art = NEWS_ARTICLES.find(a => a.id === articleId);
            if (!art) return;
            const modalBody = document.getElementById('detailModalBody');
            modalBody.innerHTML = `
                <div class="space-y-3">
                    <div class="text-xs text-gray-400"><i class="fa-regular fa-calendar mr-1"></i>${art.date} • xeduadondanang.com</div>
                    <h3 class="text-base sm:text-lg font-bold text-brand-primary leading-snug">${art.title}</h3>
                    <img src="${getDriveImgUrl(art.driveId)}" data-drive-id="${art.driveId}"
                        onerror="handleDriveImgError(this, 'Tin tuc')"
                        alt="${art.title}" class="w-full max-h-[260px] object-cover rounded-lg border border-gray-200">
                    <p class="text-xs sm:text-sm text-gray-700 leading-relaxed">${art.content}</p>
                    <div class="pt-2 border-t border-gray-100 flex flex-wrap items-center justify-between gap-2">
                        <span class="text-xs font-semibold text-brand-primary">Hotline tư vấn đặt xe: 0766.626.086</span>
                        <button type="button" onclick="closeDetailModal(); scrollToSection('bao-gia-nhanh');"
                            class="px-4 py-2 rounded-lg bg-brand-accent text-white text-xs font-semibold hover:bg-brand-accentHover">
                            Đặt xe ngay
                        </button>
                    </div>
                </div>
            `;
            openModalBox();
        }

        function openModalBox() {
            const modal = document.getElementById('detailModal');
            if (!modal) return;
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeDetailModal() {
            const modal = document.getElementById('detailModal');
            if (!modal) return;
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        function quickBookItem(itemName) {
            closeDetailModal();
            const routeBox = document.getElementById('qRoute');
            if (routeBox) routeBox.value = `Tôi muốn thuê / đặt dịch vụ: ${itemName}`;
            scrollToSection('bao-gia-nhanh');
        }

        function quickSelectRoute(routeName) {
            const routeBox = document.getElementById('qRoute');
            if (routeBox) routeBox.value = `Cần báo giá tuyến: ${routeName}`;
            scrollToSection('bao-gia-nhanh');
            showToast(`Đã chọn tuyến "${routeName}" vào form báo giá!`);
        }

        /* ==================== XỬ LÝ FORM BÁO GIÁ (KHÔNG DÙNG ALERT) ==================== */
        function handleQuoteSubmit(e) {
            e.preventDefault();
            const name = document.getElementById('qName').value.trim();
            const phone = document.getElementById('qPhone').value.trim();
            const service = document.getElementById('qService').value;
            if (!name || !phone) {
                showToast('Vui lòng nhập đầy đủ họ tên và số điện thoại.');
                return;
            }
            showToast(`Cảm ơn ${name}! Yêu cầu "${service}" đã được gửi. Chúng tôi sẽ gọi lại số ${phone} ngay!`);
            document.getElementById('quoteForm').reset();
        }

        /* ==================== MENU ĐIỆN THOẠI & TOAST ==================== */
        function toggleMobileMenu(open) {
            const drawer = document.getElementById('mobileMenuDrawer');
            const overlay = document.getElementById('mobileMenuOverlay');
            if (!drawer || !overlay) return;
            if (open) {
                overlay.classList.remove('hidden');
                drawer.classList.remove('-translate-x-full');
            } else {
                overlay.classList.add('hidden');
                drawer.classList.add('-translate-x-full');
            }
        }

        function toggleSubmenu(id) {
            const el = document.getElementById(id);
            if (el) el.classList.toggle('hidden');
        }

        let toastTimeout = null;
        function showToast(msg) {
            const box = document.getElementById('toastBox');
            const text = document.getElementById('toastMessage');
            if (!box || !text) return;
            text.textContent = msg;
            box.classList.remove('hidden');
            box.classList.add('flex');
            if (toastTimeout) clearTimeout(toastTimeout);
            toastTimeout = setTimeout(() => {
                box.classList.add('hidden');
                box.classList.remove('flex');
            }, 3800);
        }

        /* ==================== KHỞI TẠO KHI TẢI TRANG ==================== */
        window.addEventListener('DOMContentLoaded', () => {
            renderAllCategories();
            renderNews();
            updateCartUI();
            initBannerTouchSwipe();
            restartSliderTimer();

            const mobileBtn = document.getElementById('mobileMenuBtn');
            if (mobileBtn) {
                mobileBtn.addEventListener('click', () => toggleMobileMenu(true));
            }
        });
    </script>
</body>
</html>
