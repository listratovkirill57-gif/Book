# Book
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Либра — Ваша эстетичная книжная полка</title>
    
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    
    <!-- Google Fonts: Playfair Display (Serif) & Inter (Sans) -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600&family=Playfair+Display:ital,wght@0,400;0,500;0,600;0,700;1,400&display=swap" rel="stylesheet">
    
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>

    <!-- Tailwind Configuration -->
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        alabaster: '#F7F5F0',
                        parchment: '#EFECE6',
                        graphite: '#1F1E1C',
                        muted: '#6E6B64',
                        oak: '#8C5E3C',
                        'oak-dark': '#6B452A',
                        sage: '#5C6B5E',
                        'sage-light': '#E6EAE6',
                    },
                    fontFamily: {
                        serif: ['"Playfair Display"', 'Georgia', 'serif'],
                        sans: ['"Inter"', 'sans-serif'],
                    }
                }
            }
        }
    </script>

    <style>
        /* Custom Base Styles */
        body {
            background-color: #F7F5F0;
            color: #1F1E1C;
            font-family: 'Inter', sans-serif;
            -webkit-font-smoothing: antialiased;
            overflow-x: hidden;
        }

        /* Subtle paper grain texture overlay */
        body::before {
            content: "";
            position: fixed;
            inset: 0;
            background-image: radial-gradient(#1F1E1C 0.5px, transparent 0.5px);
            background-size: 24px 24px;
            opacity: 0.025;
            pointer-events: none;
            z-index: 0;
        }

        /* Glassmorphism */
        .glass {
            background: rgba(247, 245, 240, 0.85);
            backdrop-filter: blur(12px);
            -webkit-backdrop-filter: blur(12px);
            border: 1px solid rgba(140, 94, 60, 0.12);
        }

        /* Book Spine Vertical Text */
        .spine-text {
            writing-mode: vertical-rl;
            text-orientation: mixed;
            transform: rotate(180deg);
        }

        /* Realistic Shelf Plank */
        .shelf-plank {
            height: 22px;
            background: linear-gradient(180deg, #D9CBB8 0%, #BFA88F 45%, #8C6D4F 100%);
            box-shadow: 
                0 14px 24px -6px rgba(31, 30, 28, 0.22),
                inset 0 2px 3px rgba(255, 255, 255, 0.35),
                inset 0 -3px 6px rgba(0, 0, 0, 0.2);
            border-radius: 3px;
            position: relative;
        }

        .shelf-plank::after {
            content: "";
            position: absolute;
            bottom: -10px;
            left: 16px;
            right: 16px;
            height: 10px;
            background: linear-gradient(180deg, rgba(31,30,28,0.12) 0%, transparent 100%);
            pointer-events: none;
        }

        /* Book Spine Hover & Texture */
        .book-spine {
            position: relative;
            transition: transform 0.35s cubic-bezier(0.22, 1, 0.36, 1), box-shadow 0.35s ease;
            box-shadow: 
                inset -3px 0 6px rgba(0, 0, 0, 0.25),
                inset 3px 0 5px rgba(255, 255, 255, 0.18),
                2px 0 8px rgba(0, 0, 0, 0.12);
            border-top-left-radius: 3px;
            border-top-right-radius: 3px;
            cursor: pointer;
            transform-origin: bottom center;
        }

        .book-spine::before {
            /* Subtle spine binding creases */
            content: "";
            position: absolute;
            top: 10px;
            left: 0;
            right: 0;
            height: 2px;
            background: rgba(255, 255, 255, 0.15);
            box-shadow: 0 3px 0 rgba(0, 0, 0, 0.15);
        }

        .book-spine::after {
            content: "";
            position: absolute;
            bottom: 12px;
            left: 0;
            right: 0;
            height: 2px;
            background: rgba(255, 255, 255, 0.15);
            box-shadow: 0 -3px 0 rgba(0, 0, 0, 0.15);
        }

        .book-spine:hover {
            transform: translateY(-14px) scale(1.03);
            box-shadow: 
                inset -3px 0 6px rgba(0, 0, 0, 0.2),
                inset 3px 0 5px rgba(255, 255, 255, 0.22),
                0 18px 24px -4px rgba(31, 30, 28, 0.28);
            z-index: 20;
        }

        /* Animations */
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }
        .animate-fade-in {
            animation: fadeIn 0.4s ease forwards;
        }

        /* Custom Scrollbar */
        ::-webkit-scrollbar {
            width: 6px;
            height: 6px;
        }
        ::-webkit-scrollbar-track {
            background: #F7F5F0;
        }
        ::-webkit-scrollbar-thumb {
            background: #D1C7BA;
            border-radius: 3px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #8C5E3C;
        }
    </style>
</head>
<body class="min-h-screen flex flex-col relative selection:bg-oak selection:text-white">

    <!-- ==================== TOAST NOTIFICATION CONTAINER ==================== -->
    <div id="toast-container" class="fixed top-5 right-5 z-50 flex flex-col gap-3 max-w-sm w-full px-4 sm:px-0 pointer-events-none"></div>

    <!-- ==================== AUTH SCREEN ==================== -->
    <div id="auth-screen" class="hidden min-h-screen flex items-center justify-center p-4 sm:p-6 relative z-10">
        <div class="w-full max-w-5xl grid grid-cols-1 lg:grid-cols-12 rounded-3xl overflow-hidden shadow-2xl border border-oak/15 bg-white/80 backdrop-blur-md animate-fade-in">
            
            <!-- Left Visual Side -->
            <div class="lg:col-span-5 bg-graphite text-alabaster p-8 sm:p-12 flex flex-col justify-between relative overflow-hidden">
                <div class="absolute inset-0 opacity-10 pointer-events-none" style="background: radial-gradient(circle at 20% 20%, #8C5E3C 0%, transparent 60%);"></div>
                
                <div class="relative z-10">
                    <div class="flex items-center gap-3 mb-10">
                        <div class="w-10 h-10 rounded-full bg-oak flex items-center justify-center text-white shadow-lg">
                            <i data-lucide="book-open" class="w-5 h-5"></i>
                        </div>
                        <span class="font-serif text-2xl tracking-wide font-semibold">Либра</span>
                    </div>
                    
                    <h1 class="font-serif text-3xl sm:text-4xl leading-tight mb-5 text-white">
                        Ваша личная библиотека в эстетике тихой роскоши.
                    </h1>
                    <p class="text-alabaster/70 text-sm sm:text-base leading-relaxed font-light">
                        Фотографируйте корешки любимых книг, а искусственный интеллект бережно распознает их и расставит на ваших виртуальных полках.
                    </p>
                </div>

                <!-- Decorative Miniature Book Spines -->
                <div class="relative z-10 mt-12 flex items-end gap-2 h-28 border-b-4 border-oak/80 pb-0.5 px-2">
                    <div class="w-7 h-20 rounded-t-sm bg-[#8C5E3C] shadow-inner"></div>
                    <div class="w-9 h-24 rounded-t-sm bg-[#5C6B5E] shadow-inner"></div>
                    <div class="w-6 h-16 rounded-t-sm bg-[#C49A6C] shadow-inner"></div>
                    <div class="w-8 h-28 rounded-t-sm bg-[#4A5568] shadow-inner"></div>
                    <div class="w-7 h-22 rounded-t-sm bg-[#7B3F3F] shadow-inner"></div>
                    <div class="w-10 h-24 rounded-t-sm bg-[#D8D1C5] shadow-inner"></div>
                </div>
            </div>

            <!-- Right Form Side -->
            <div class="lg:col-span-7 p-8 sm:p-12 flex flex-col justify-center bg-alabaster/60">
                
                <!-- Auth Mode Tabs -->
                <div id="auth-tabs" class="flex gap-6 border-b border-graphite/10 mb-8">
                    <button id="tab-login" onclick="switchAuthMode('login')" class="pb-3 text-sm font-medium border-b-2 border-oak text-graphite transition-colors">
                        Вход в аккаунт
                    </button>
                    <button id="tab-register" onclick="switchAuthMode('register')" class="pb-3 text-sm font-medium border-b-2 border-transparent text-muted hover:text-graphite transition-colors">
                        Регистрация
                    </button>
                </div>

                <!-- Login Form -->
                <form id="form-login" onsubmit="handleLogin(event)" class="space-y-5">
                    <div>
                        <label class="block text-xs font-medium uppercase tracking-wider text-muted mb-2">Электронная почта</label>
                        <input type="email" id="login-email" required placeholder="reader@example.com" 
                            class="w-full px-4 py-3 rounded-xl bg-white border border-graphite/15 focus:border-oak focus:ring-2 focus:ring-oak/20 outline-none transition-all text-sm">
                    </div>
                    <div>
                        <div class="flex justify-between items-center mb-2">
                            <label class="block text-xs font-medium uppercase tracking-wider text-muted">Пароль</label>
                            <button type="button" onclick="switchAuthMode('reset')" class="text-xs text-oak hover:underline font-medium">
                                Забыли пароль?
                            </button>
                        </div>
                        <input type="password" id="login-password" required placeholder="••••••••" 
                            class="w-full px-4 py-3 rounded-xl bg-white border border-graphite/15 focus:border-oak focus:ring-2 focus:ring-oak/20 outline-none transition-all text-sm">
                    </div>
                    <button type="submit" id="btn-login" class="w-full py-3.5 rounded-xl bg-graphite text-white font-medium text-sm hover:bg-oak transition-colors shadow-lg shadow-graphite/10 flex items-center justify-center gap-2">
                        <span>Войти в библиотеку</span>
                        <i data-lucide="arrow-right" class="w-4 h-4"></i>
                    </button>
                </form>

                <!-- Register Form -->
                <form id="form-register" onsubmit="handleRegister(event)" class="hidden space-y-5">
                    <div>
                        <label class="block text-xs font-medium uppercase tracking-wider text-muted mb-2">Имя или никнейм</label>
                        <input type="text" id="register-name" required placeholder="Например, Анна" 
                            class="w-full px-4 py-3 rounded-xl bg-white border border-graphite/15 focus:border-oak focus:ring-2 focus:ring-oak/20 outline-none transition-all text-sm">
                    </div>
                    <div>
                        <label class="block text-xs font-medium uppercase tracking-wider text-muted mb-2">Электронная почта</label>
                        <input type="email" id="register-email" required placeholder="reader@example.com" 
                            class="w-full px-4 py-3 rounded-xl bg-white border border-graphite/15 focus:border-oak focus:ring-2 focus:ring-oak/20 outline-none transition-all text-sm">
                    </div>
                    <div>
                        <label class="block text-xs font-medium uppercase tracking-wider text-muted mb-2">Пароль (минимум 6 символов)</label>
                        <input type="password" id="register-password" required minlength="6" placeholder="••••••••" 
                            class="w-full px-4 py-3 rounded-xl bg-white border border-graphite/15 focus:border-oak focus:ring-2 focus:ring-oak/20 outline-none transition-all text-sm">
                    </div>
                    <button type="submit" id="btn-register" class="w-full py-3.5 rounded-xl bg-oak text-white font-medium text-sm hover:bg-oak-dark transition-colors shadow-lg shadow-oak/20 flex items-center justify-center gap-2">
                        <span>Зарегистрироваться</span>
                        <i data-lucide="sparkles" class="w-4 h-4"></i>
                    </button>
                </form>

                <!-- Password Reset Form -->
                <form id="form-reset" onsubmit="handlePasswordReset(event)" class="hidden space-y-5">
                    <div class="mb-2">
                        <h3 class="font-serif text-2xl text-graphite mb-1">Сброс пароля</h3>
                        <p class="text-sm text-muted">Введите вашу электронную почту, и мы отправим ссылку для восстановления доступа.</p>
                    </div>
                    <div>
                        <label class="block text-xs font-medium uppercase tracking-wider text-muted mb-2">Электронная почта</label>
                        <input type="email" id="reset-email" required placeholder="reader@example.com" 
                            class="w-full px-4 py-3 rounded-xl bg-white border border-graphite/15 focus:border-oak focus:ring-2 focus:ring-oak/20 outline-none transition-all text-sm">
                    </div>
                    <button type="submit" id="btn-reset" class="w-full py-3.5 rounded-xl bg-graphite text-white font-medium text-sm hover:bg-oak transition-colors flex items-center justify-center gap-2">
                        <span>Отправить ссылку</span>
                    </button>
                    <button type="button" onclick="switchAuthMode('login')" class="w-full py-2.5 text-sm text-muted hover:text-graphite transition-colors">
                        ← Вернуться ко входу
                    </button>
                </form>

                <!-- Verification Sent Message -->
                <div id="auth-verification-notice" class="hidden text-center space-y-4 py-4">
                    <div class="w-16 h-16 rounded-full bg-sage-light text-sage mx-auto flex items-center justify-center">
                        <i data-lucide="mail-check" class="w-8 h-8"></i>
                    </div>
                    <h3 class="font-serif text-2xl text-graphite">Подтвердите вашу почту</h3>
                    <p class="text-sm text-muted leading-relaxed">
                        Мы отправили письмо со ссылкой для подтверждения на адрес <strong id="verify-email-text" class="text-graphite"></strong>. Пожалуйста, перейдите по ней, чтобы активировать аккаунт.
                    </p>
                    <div class="flex flex-col sm:flex-row gap-3 justify-center pt-2">
                        <button onclick="handleResendVerification()" class="px-5 py-2.5 rounded-xl bg-white border border-graphite/15 text-sm font-medium hover:bg-parchment transition-colors">
                            Отправить письмо повторно
                        </button>
                        <button onclick="enterAppAfterVerifyNotice()" class="px-5 py-2.5 rounded-xl bg-oak text-white text-sm font-medium hover:bg-oak-dark transition-colors">
                            Перейти к полке
                        </button>
                    </div>
                </div>

            </div>
        </div>
    </div>

    <!-- ==================== MAIN APP SCREEN ==================== -->
    <div id="app-screen" class="hidden flex-col min-h-screen relative z-10">
        
        <!-- Email Verification Banner (Shown if email not verified) -->
        <div id="unverified-banner" class="hidden bg-oak text-white px-4 py-2.5 text-xs sm:text-sm">
            <div class="max-w-7xl mx-auto flex flex-wrap items-center justify-between gap-3">
                <div class="flex items-center gap-2">
                    <i data-lucide="alert-circle" class="w-4 h-4 shrink-0"></i>
                    <span>Пожалуйста, подтвердите вашу электронную почту, перейдя по ссылке из письма.</span>
                </div>
                <div class="flex items-center gap-3">
                    <button onclick="checkVerificationStatus()" class="underline hover:text-alabaster font-medium">Я подтвердил(а)</button>
                    <span class="opacity-40">|</span>
                    <button onclick="handleResendVerification()" class="underline hover:text-alabaster font-medium">Отправить снова</button>
                </div>
            </div>
        </div>

        <!-- Header -->
        <header class="sticky top-0 z-30 glass border-b border-oak/10">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between gap-4">
                
                <!-- Brand -->
                <div class="flex items-center gap-3">
                    <div class="w-10 h-10 rounded-full bg-graphite text-alabaster flex items-center justify-center shadow-sm">
                        <i data-lucide="book-open" class="w-5 h-5"></i>
                    </div>
                    <div>
                        <h1 class="font-serif text-xl sm:text-2xl font-semibold tracking-tight leading-none">Либра</h1>
                        <p id="user-greeting" class="text-[11px] text-muted mt-0.5 truncate max-w-[140px] sm:max-w-xs">Личная библиотека</p>
                    </div>
                </div>

                <!-- Actions -->
                <div class="flex items-center gap-2 sm:gap-3">
                    <button onclick="openScanModal()" class="px-3.5 sm:px-5 py-2.5 rounded-full bg-oak text-white text-xs sm:text-sm font-medium hover:bg-oak-dark transition-all shadow-md shadow-oak/20 flex items-center gap-2">
                        <i data-lucide="camera" class="w-4 h-4"></i>
                        <span>Сканировать корешок</span>
                    </button>
                    <button onclick="openBookFormModal()" class="p-2.5 sm:px-4 sm:py-2.5 rounded-full bg-white border border-graphite/15 text-graphite text-xs sm:text-sm font-medium hover:bg-parchment transition-colors flex items-center gap-2" title="Добавить вручную">
                        <i data-lucide="plus" class="w-4 h-4"></i>
                        <span class="hidden md:inline">Вручную</span>
                    </button>
                    <button onclick="handleLogout()" class="p-2.5 rounded-full text-muted hover:text-graphite hover:bg-graphite/5 transition-colors" title="Выйти">
                        <i data-lucide="log-out" class="w-4 h-4"></i>
                    </button>
                </div>
            </div>
        </header>

        <!-- Toolbar: Stats, Search, Filter, View Toggle -->
        <main class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-8 sm:py-10">
            
            <div class="flex flex-col md:flex-row md:items-center justify-between gap-4 mb-10">
                
                <!-- Search & Status Filters -->
                <div class="flex flex-col sm:flex-row gap-3 flex-1">
                    <div class="relative flex-1 max-w-md">
                        <i data-lucide="search" class="w-4 h-4 text-muted absolute left-3.5 top-1/2 -translate-y-1/2"></i>
                        <input type="text" id="search-input" oninput="renderLibrary()" placeholder="Поиск по названию или автору..." 
                            class="w-full pl-10 pr-4 py-2.5 rounded-full bg-white border border-graphite/10 focus:border-oak focus:ring-2 focus:ring-oak/15 outline-none text-sm transition-all shadow-sm">
                    </div>

                    <div class="flex items-center gap-1.5 bg-parchment/80 p-1 rounded-full overflow-x-auto">
                        <button onclick="setFilter('all')" data-filter="all" class="filter-btn px-3.5 py-1.5 rounded-full text-xs font-medium bg-white text-graphite shadow-sm transition-all whitespace-nowrap">Все</button>
                        <button onclick="setFilter('Прочитано')" data-filter="Прочитано" class="filter-btn px-3.5 py-1.5 rounded-full text-xs font-medium text-muted hover:text-graphite transition-all whitespace-nowrap">Прочитано</button>
                        <button onclick="setFilter('Читаю сейчас')" data-filter="Читаю сейчас" class="filter-btn px-3.5 py-1.5 rounded-full text-xs font-medium text-muted hover:text-graphite transition-all whitespace-nowrap">Читаю</button>
                        <button onclick="setFilter('В планах')" data-filter="В планах" class="filter-btn px-3.5 py-1.5 rounded-full text-xs font-medium text-muted hover:text-graphite transition-all whitespace-nowrap">В планах</button>
                    </div>
                </div>

                <!-- View Toggle & Counter -->
                <div class="flex items-center justify-between sm:justify-end gap-4">
                    <span id="books-count" class="text-xs text-muted font-medium">0 книг</span>
                    <div class="flex items-center bg-parchment/80 p-1 rounded-full">
                        <button onclick="setView('shelf')" id="view-btn-shelf" class="px-3 py-1.5 rounded-full text-xs font-medium bg-white text-graphite shadow-sm flex items-center gap-1.5 transition-all">
                            <i data-lucide="library" class="w-3.5 h-3.5"></i>
                            <span>Полки</span>
                        </button>
                        <button onclick="setView('grid')" id="view-btn-grid" class="px-3 py-1.5 rounded-full text-xs font-medium text-muted hover:text-graphite flex items-center gap-1.5 transition-all">
                            <i data-lucide="layout-grid" class="w-3.5 h-3.5"></i>
                            <span>Сетка</span>
                        </button>
                    </div>
                </div>
            </div>

            <!-- Loading State -->
            <div id="library-loading" class="py-20 text-center hidden">
                <div class="w-8 h-8 border-2 border-oak border-t-transparent rounded-full animate-spin mx-auto mb-3"></div>
                <p class="text-sm text-muted">Расставляем книги на полках...</p>
            </div>

            <!-- Empty State -->
            <div id="library-empty" class="hidden py-20 text-center max-w-md mx-auto">
                <div class="w-20 h-20 rounded-full bg-parchment flex items-center justify-center mx-auto mb-5 text-oak">
                    <i data-lucide="book-dashed" class="w-9 h-9"></i>
                </div>
                <h2 class="font-serif text-2xl text-graphite mb-2">Ваша полка пока пуста</h2>
                <p class="text-sm text-muted mb-6 leading-relaxed">
                    Сфотографируйте корешок вашей первой книги с помощью камеры или добавьте её вручную.
                </p>
                <div class="flex justify-center gap-3">
                    <button onclick="openScanModal()" class="px-5 py-2.5 rounded-full bg-oak text-white text-sm font-medium hover:bg-oak-dark transition-colors shadow-md">
                        Сканировать корешок
                    </button>
                    <button onclick="openBookFormModal()" class="px-5 py-2.5 rounded-full bg-white border border-graphite/15 text-graphite text-sm font-medium hover:bg-parchment transition-colors">
                        Добавить вручную
                    </button>
                </div>
            </div>

            <!-- Shelf View Container -->
            <div id="shelf-view" class="space-y-14"></div>

            <!-- Grid View Container -->
            <div id="grid-view" class="hidden grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-6"></div>

        </main>
    </div>

    <!-- ==================== MODAL: AI SCAN SPINE ==================== -->
    <div id="scan-modal" class="hidden fixed inset-0 z-50 flex items-center justify-center p-4 bg-graphite/40 backdrop-blur-sm">
        <div class="glass rounded-3xl w-full max-w-lg overflow-hidden shadow-2xl animate-fade-in">
            <div class="px-6 py-5 border-b border-graphite/10 flex items-center justify-between">
                <div class="flex items-center gap-2.5">
                    <i data-lucide="sparkles" class="w-5 h-5 text-oak"></i>
                    <h3 class="font-serif text-xl font-semibold">ИИ-сканер корешков</h3>
                </div>
                <button onclick="closeScanModal()" class="p-1.5 rounded-full hover:bg-graphite/5 text-muted hover:text-graphite">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>

            <div class="p-6 space-y-5">
                <!-- Preview / Upload Zone -->
                <div id="scan-dropzone" class="relative border-2 border-dashed border-oak/30 rounded-2xl p-6 text-center bg-white/60 hover:bg-white transition-colors">
                    <img id="scan-preview-img" class="hidden max-h-64 mx-auto rounded-xl shadow-md mb-4 object-contain" alt="Предпросмотр корешка">
                    
                    <div id="scan-placeholder" class="py-6">
                        <div class="w-14 h-14 rounded-full bg-parchment text-oak flex items-center justify-center mx-auto mb-3">
                            <i data-lucide="camera" class="w-7 h-7"></i>
                        </div>
                        <p class="text-sm font-medium text-graphite mb-1">Сфотографируйте корешок книги</p>
                        <p class="text-xs text-muted">Постарайтесь, чтобы название и автор были в фокусе</p>
                    </div>

                    <!-- Hidden file inputs -->
                    <input type="file" id="camera-input" accept="image/*" capture="environment" onchange="handleImageSelected(event)" class="hidden">
                    <input type="file" id="gallery-input" accept="image/*" onchange="handleImageSelected(event)" class="hidden">

                    <div class="flex flex-wrap justify-center gap-3 mt-4">
                        <button type="button" onclick="document.getElementById('camera-input').click()" class="px-4 py-2.5 rounded-full bg-oak text-white text-xs sm:text-sm font-medium hover:bg-oak-dark transition-colors flex items-center gap-2 shadow-sm">
                            <i data-lucide="camera" class="w-4 h-4"></i>
                            Сделать фото
                        </button>
                        <button type="button" onclick="document.getElementById('gallery-input').click()" class="px-4 py-2.5 rounded-full bg-white border border-graphite/15 text-graphite text-xs sm:text-sm font-medium hover:bg-parchment transition-colors flex items-center gap-2">
                            <i data-lucide="image" class="w-4 h-4"></i>
                            Из галереи
                        </button>
                    </div>
                </div>

                <!-- AI Scanning Progress -->
                <div id="scan-status" class="hidden py-3 px-4 rounded-xl bg-sage-light text-sage flex items-center gap-3 text-sm">
                    <div class="w-4 h-4 border-2 border-sage border-t-transparent rounded-full animate-spin shrink-0"></div>
                    <span>ИИ изучает корешок книги...</span>
                </div>

                <div id="scan-error" class="hidden py-3 px-4 rounded-xl bg-red-50 text-red-700 text-xs sm:text-sm"></div>
            </div>
        </div>
    </div>

    <!-- ==================== MODAL: ADD / EDIT BOOK FORM ==================== -->
    <div id="book-form-modal" class="hidden fixed inset-0 z-50 flex items-center justify-center p-4 bg-graphite/40 backdrop-blur-sm">
        <div class="glass rounded-3xl w-full max-w-lg max-h-[92vh] overflow-y-auto shadow-2xl animate-fade-in">
            <div class="px-6 py-5 border-b border-graphite/10 flex items-center justify-between sticky top-0 glass z-10">
                <h3 id="book-form-title" class="font-serif text-xl font-semibold">Добавить книгу на полку</h3>
                <button onclick="closeBookFormModal()" class="p-1.5 rounded-full hover:bg-graphite/5 text-muted hover:text-graphite">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>

            <form id="book-form" onsubmit="handleSaveBook(event)" class="p-6 space-y-4">
                <input type="hidden" id="book-id">

                <div>
                    <label class="block text-xs font-medium uppercase tracking-wider text-muted mb-1.5">Название книги *</label>
                    <input type="text" id="book-title" required placeholder="Например, Мастер и Маргарита" 
                        class="w-full px-4 py-2.5 rounded-xl bg-white border border-graphite/15 focus:border-oak outline-none text-sm">
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                    <div>
                        <label class="block text-xs font-medium uppercase tracking-wider text-muted mb-1.5">Автор *</label>
                        <input type="text" id="book-author" required placeholder="Михаил Булгаков" 
                            class="w-full px-4 py-2.5 rounded-xl bg-white border border-graphite/15 focus:border-oak outline-none text-sm">
                    </div>
                    <div>
                        <label class="block text-xs font-medium uppercase tracking-wider text-muted mb-1.5">Год издания</label>
                        <input type="number" id="book-year" placeholder="1967" 
                            class="w-full px-4 py-2.5 rounded-xl bg-white border border-graphite/15 focus:border-oak outline-none text-sm">
                    </div>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                    <div>
                        <label class="block text-xs font-medium uppercase tracking-wider text-muted mb-1.5">Жанр</label>
                        <input type="text" id="book-genre" placeholder="Классика, Роман" 
                            class="w-full px-4 py-2.5 rounded-xl bg-white border border-graphite/15 focus:border-oak outline-none text-sm">
                    </div>
                    <div>
                        <label class="block text-xs font-medium uppercase tracking-wider text-muted mb-1.5">Статус</label>
                        <select id="book-status" class="w-full px-4 py-2.5 rounded-xl bg-white border border-graphite/15 focus:border-oak outline-none text-sm">
                            <option value="В планах">В планах</option>
                            <option value="Читаю сейчас">Читаю сейчас</option>
                            <option value="Прочитано">Прочитано</option>
                        </select>
                    </div>
                </div>

                <!-- Color Picker Palette -->
                <div>
                    <label class="block text-xs font-medium uppercase tracking-wider text-muted mb-2">Цвет корешка</label>
                    <div class="flex flex-wrap items-center gap-2.5" id="color-swatches">
                        <!-- Populated via JS -->
                    </div>
                    <input type="hidden" id="book-color" value="#8C5E3C">
                </div>

                <!-- Rating -->
                <div>
                    <label class="block text-xs font-medium uppercase tracking-wider text-muted mb-1.5">Оценка</label>
                    <div class="flex items-center gap-1" id="form-rating-stars">
                        <!-- Stars rendered via JS -->
                    </div>
                    <input type="hidden" id="book-rating" value="0">
                </div>

                <div>
                    <label class="block text-xs font-medium uppercase tracking-wider text-muted mb-1.5">Личная заметка</label>
                    <textarea id="book-note" rows="3" placeholder="Впечатления, любимые цитаты..." 
                        class="w-full px-4 py-2.5 rounded-xl bg-white border border-graphite/15 focus:border-oak outline-none text-sm resize-none"></textarea>
                </div>

                <div class="pt-2 flex justify-end gap-3">
                    <button type="button" onclick="closeBookFormModal()" class="px-5 py-2.5 rounded-full text-sm text-muted hover:text-graphite transition-colors">
                        Отмена
                    </button>
                    <button type="submit" id="btn-save-book" class="px-6 py-2.5 rounded-full bg-oak text-white text-sm font-medium hover:bg-oak-dark transition-colors shadow-md">
                        Поставить на полку
                    </button>
                </div>
            </form>
        </div>
    </div>

    <!-- ==================== MODAL: BOOK DETAILS ==================== -->
    <div id="book-detail-modal" class="hidden fixed inset-0 z-50 flex items-center justify-center p-4 bg-graphite/40 backdrop-blur-sm">
        <div class="glass rounded-3xl w-full max-w-md overflow-hidden shadow-2xl animate-fade-in">
            <div id="detail-header" class="p-6 sm:p-8 text-white relative">
                <button onclick="closeDetailModal()" class="absolute top-4 right-4 p-2 rounded-full bg-black/20 hover:bg-black/35 text-white transition-colors">
                    <i data-lucide="x" class="w-4 h-4"></i>
                </button>
                <span id="detail-status-badge" class="inline-block px-3 py-1 rounded-full bg-white/20 backdrop-blur-md text-[11px] font-medium uppercase tracking-wider mb-4"></span>
                <h2 id="detail-title" class="font-serif text-2xl sm:text-3xl leading-snug mb-1"></h2>
                <p id="detail-author" class="text-white/85 text-sm sm:text-base"></p>
            </div>

            <div class="p-6 sm:p-8 bg-alabaster space-y-5">
                <div class="flex items-center justify-between text-sm border-b border-graphite/10 pb-4">
                    <div>
                        <span class="text-muted text-xs block">Жанр</span>
                        <span id="detail-genre" class="font-medium text-graphite">—</span>
                    </div>
                    <div class="text-center">
                        <span class="text-muted text-xs block">Год</span>
                        <span id="detail-year" class="font-medium text-graphite">—</span>
                    </div>
                    <div class="text-right">
                        <span class="text-muted text-xs block">Оценка</span>
                        <div id="detail-rating" class="flex items-center justify-end gap-0.5 text-oak mt-0.5"></div>
                    </div>
                </div>

                <div>
                    <span class="text-muted text-xs uppercase tracking-wider block mb-1.5">Личная заметка</span>
                    <p id="detail-note" class="text-sm text-graphite/80 leading-relaxed italic bg-white/60 p-3.5 rounded-xl border border-graphite/5"></p>
                </div>

                <div class="flex items-center justify-between pt-2">
                    <button onclick="deleteCurrentBook()" class="px-4 py-2 rounded-full text-xs font-medium text-red-600 hover:bg-red-50 transition-colors flex items-center gap-1.5">
                        <i data-lucide="trash-2" class="w-3.5 h-3.5"></i>
                        Убрать с полки
                    </button>
                    <button onclick="editCurrentBook()" class="px-5 py-2.5 rounded-full bg-graphite text-white text-xs sm:text-sm font-medium hover:bg-oak transition-colors flex items-center gap-1.5 shadow-sm">
                        <i data-lucide="edit-3" class="w-3.5 h-3.5"></i>
                        Редактировать
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- ==================== APPLICATION LOGIC & FIREBASE ==================== -->
    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { 
            getAuth, 
            createUserWithEmailAndPassword, 
            signInWithEmailAndPassword, 
            signOut, 
            onAuthStateChanged, 
            updateProfile, 
            sendEmailVerification, 
            sendPasswordResetEmail,
            signInWithCustomToken,
            signInAnonymously
        } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
        import { 
            getFirestore, 
            collection, 
            addDoc, 
            updateDoc, 
            deleteDoc, 
            doc, 
            onSnapshot 
        } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

        // 1. Firebase Configuration & Initialization
        const appId = typeof __app_id !== 'undefined' ? __app_id : 'default-app-id';
        const firebaseConfig = typeof __firebase_config !== 'undefined' ? JSON.parse(__firebase_config) : {
            // Замените на ваши ключи Firebase при публикации на своём домене
            apiKey: "",
            authDomain: "",
            projectId: "",
            storageBucket: "",
            messagingSenderId: "",
            appId: ""
        };

        const app = initializeApp(firebaseConfig);
        const auth = getAuth(app);
        const db = getFirestore(app);

        // App State
        let currentUser = null;
        let books = [];
        let unsubscribeBooks = null;
        let currentFilter = 'all';
        let currentView = 'shelf';
        let selectedBookId = null;

        // Curated Spine Palette ("Quiet Luxury")
        const SPINE_PALETTE = [
            '#8C5E3C', // Терракотовый дуб
            '#5C6B5E', // Приглушённый шалфей
            '#7B3F3F', // Винный / Бордо
            '#3F4F5E', // Пыльно-синий
            '#B88B4A', // Горчичная охра
            '#2F2D2B', // Глубокий графит
            '#6E5D4F', // Тёплый тауп
            '#A36B52', // Глиняный
            '#4A5D4E', // Лесной мох
            '#D4C8B8', // Льняной кремовый
        ];

        // Expose functions to global scope for inline HTML handlers
        window.switchAuthMode = switchAuthMode;
        window.handleLogin = handleLogin;
        window.handleRegister = handleRegister;
        window.handlePasswordReset = handlePasswordReset;
        window.handleResendVerification = handleResendVerification;
        window.checkVerificationStatus = checkVerificationStatus;
        window.enterAppAfterVerifyNotice = enterAppAfterVerifyNotice;
        window.handleLogout = handleLogout;
        window.setFilter = setFilter;
        window.setView = setView;
        window.renderLibrary = renderLibrary;
        window.openScanModal = openScanModal;
        window.closeScanModal = closeScanModal;
        window.handleImageSelected = handleImageSelected;
        window.openBookFormModal = openBookFormModal;
        window.closeBookFormModal = closeBookFormModal;
        window.handleSaveBook = handleSaveBook;
        window.openDetailModal = openDetailModal;
        window.closeDetailModal = closeDetailModal;
        window.editCurrentBook = editCurrentBook;
        window.deleteCurrentBook = deleteCurrentBook;

        // Initialize Icons & Form UI
        window.addEventListener('DOMContentLoaded', () => {
            lucide.createIcons();
            initColorSwatches();
            initRatingStars();
        });

        // Toast Notification System (Replaces alert)
        function showToast(message, type = 'info') {
            const container = document.getElementById('toast-container');
            const toast = document.createElement('div');
            const bgClass = type === 'error' ? 'bg-red-600 text-white' : 
                            type === 'success' ? 'bg-sage text-white' : 'bg-graphite text-alabaster';
            
            toast.className = `pointer-events-auto px-4 py-3 rounded-2xl shadow-xl text-sm flex items-center gap-3 animate-fade-in ${bgClass}`;
            const iconName = type === 'error' ? 'alert-triangle' : type === 'success' ? 'check-circle' : 'info';
            toast.innerHTML = `<i data-lucide="${iconName}" class="w-4 h-4 shrink-0"></i><span>${message}</span>`;
            container.appendChild(toast);
            lucide.createIcons({ nodes: [toast] });

            setTimeout(() => {
                toast.style.opacity = '0';
                toast.style.transform = 'translateY(-10px)';
                toast.style.transition = 'all 0.3s ease';
                setTimeout(() => toast.remove(), 300);
            }, 4000);
        }

        // ==================== AUTHENTICATION ====================
        onAuthStateChanged(auth, (user) => {
            currentUser = user;
            const authScreen = document.getElementById('auth-screen');
            const appScreen = document.getElementById('app-screen');
            const banner = document.getElementById('unverified-banner');

            if (user) {
                authScreen.classList.add('hidden');
                appScreen.classList.remove('hidden');
                appScreen.classList.add('flex');

                const name = user.displayName || user.email?.split('@')[0] || 'Читатель';
                document.getElementById('user-greeting').textContent = `Библиотека — ${name}`;

                if (!user.emailVerified && !user.isAnonymous) {
                    banner.classList.remove('hidden');
                } else {
                    banner.classList.add('hidden');
                }

                subscribeToBooks(user.uid);
            } else {
                appScreen.classList.add('hidden');
                appScreen.classList.remove('flex');
                authScreen.classList.remove('hidden');
                if (unsubscribeBooks) {
                    unsubscribeBooks();
                    unsubscribeBooks = null;
                }
                books = [];
            }
            lucide.createIcons();
        });

        function switchAuthMode(mode) {
            const tabLogin = document.getElementById('tab-login');
            const tabRegister = document.getElementById('tab-register');
            const formLogin = document.getElementById('form-login');
            const formRegister = document.getElementById('form-register');
            const formReset = document.getElementById('form-reset');
            const verifyNotice = document.getElementById('auth-verification-notice');
            const tabs = document.getElementById('auth-tabs');

            formLogin.classList.add('hidden');
            formRegister.classList.add('hidden');
            formReset.classList.add('hidden');
            verifyNotice.classList.add('hidden');
            tabs.classList.remove('hidden');

            tabLogin.className = 'pb-3 text-sm font-medium border-b-2 border-transparent text-muted hover:text-graphite transition-colors';
            tabRegister.className = 'pb-3 text-sm font-medium border-b-2 border-transparent text-muted hover:text-graphite transition-colors';

            if (mode === 'login') {
                formLogin.classList.remove('hidden');
                tabLogin.className = 'pb-3 text-sm font-medium border-b-2 border-oak text-graphite transition-colors';
            } else if (mode === 'register') {
                formRegister.classList.remove('hidden');
                tabRegister.className = 'pb-3 text-sm font-medium border-b-2 border-oak text-graphite transition-colors';
            } else if (mode === 'reset') {
                tabs.classList.add('hidden');
                formReset.classList.remove('hidden');
            }
        }

        async function handleLogin(e) {
            e.preventDefault();
            const email = document.getElementById('login-email').value.trim();
            const password = document.getElementById('login-password').value;
            const btn = document.getElementById('btn-login');

            try {
                btn.disabled = true;
                btn.innerHTML = `<div class="w-4 h-4 border-2 border-white border-t-transparent rounded-full animate-spin"></div><span>Вход...</span>`;
                await signInWithEmailAndPassword(auth, email, password);
                showToast('С возвращением в вашу библиотеку!', 'success');
            } catch (error) {
                showToast('Неверная почта или пароль.', 'error');
            } finally {
                btn.disabled = false;
                btn.innerHTML = `<span>Войти в библиотеку</span><i data-lucide="arrow-right" class="w-4 h-4"></i>`;
                lucide.createIcons();
            }
        }

        async function handleRegister(e) {
            e.preventDefault();
            const name = document.getElementById('register-name').value.trim();
            const email = document.getElementById('register-email').value.trim();
            const password = document.getElementById('register-password').value;
            const btn = document.getElementById('btn-register');

            try {
                btn.disabled = true;
                btn.innerHTML = `<div class="w-4 h-4 border-2 border-white border-t-transparent rounded-full animate-spin"></div><span>Создаём полку...</span>`;
                const cred = await createUserWithEmailAndPassword(auth, email, password);
                await updateProfile(cred.user, { displayName: name });
                await sendEmailVerification(cred.user);

                document.getElementById('verify-email-text').textContent = email;
                document.getElementById('form-register').classList.add('hidden');
                document.getElementById('auth-tabs').classList.add('hidden');
                document.getElementById('auth-verification-notice').classList.remove('hidden');
                showToast('Аккаунт создан! Письмо отправлено на почту.', 'success');
            } catch (error) {
                let msg = 'Не удалось зарегистрироваться. Проверьте данные.';
                if (error.code === 'auth/email-already-in-use') msg = 'Эта почта уже зарегистрирована.';
                showToast(msg, 'error');
            } finally {
                btn.disabled = false;
                btn.innerHTML = `<span>Зарегистрироваться</span><i data-lucide="sparkles" class="w-4 h-4"></i>`;
                lucide.createIcons();
            }
        }

        async function handlePasswordReset(e) {
            e.preventDefault();
            const email = document.getElementById('reset-email').value.trim();
            try {
                await sendPasswordResetEmail(auth, email);
                showToast('Ссылка для сброса пароля отправлена на вашу почту.', 'success');
                switchAuthMode('login');
            } catch (error) {
                showToast('Не удалось отправить письмо. Проверьте адрес почты.', 'error');
            }
        }

        async function handleResendVerification() {
            if (!auth.currentUser) return;
            try {
                await sendEmailVerification(auth.currentUser);
                showToast('Письмо с подтверждением отправлено повторно.', 'success');
            } catch (error) {
                showToast('Подождите немного перед повторной отправкой.', 'error');
            }
        }

        async function checkVerificationStatus() {
            if (!auth.currentUser) return;
            await auth.currentUser.reload();
            if (auth.currentUser.emailVerified) {
                document.getElementById('unverified-banner').classList.add('hidden');
                showToast('Спасибо! Ваша почта подтверждена.', 'success');
            } else {
                showToast('Почта пока не подтверждена. Перейдите по ссылке в письме.', 'info');
            }
        }

        function enterAppAfterVerifyNotice() {
            document.getElementById('auth-screen').classList.add('hidden');
            document.getElementById('app-screen').classList.remove('hidden');
            document.getElementById('app-screen').classList.add('flex');
        }

        async function handleLogout() {
            await signOut(auth);
            showToast('Вы вышли из аккаунта.', 'info');
        }

        // ==================== FIRESTORE SYNC ====================
        function subscribeToBooks(userId) {
            if (unsubscribeBooks) unsubscribeBooks();
            document.getElementById('library-loading').classList.remove('hidden');

            const colRef = collection(db, 'artifacts', appId, 'users', userId, 'books');
            unsubscribeBooks = onSnapshot(colRef, (snapshot) => {
                document.getElementById('library-loading').classList.add('hidden');
                books = snapshot.docs.map(d => ({ id: d.id, ...d.data() }));
                books.sort((a, b) => (b.createdAt || 0) - (a.createdAt || 0));
                renderLibrary();
            }, (err) => {
                document.getElementById('library-loading').classList.add('hidden');
                showToast('Ошибка загрузки книг.', 'error');
            });
        }

        // ==================== RENDERING: SHELF & GRID ====================
        function setFilter(status) {
            currentFilter = status;
            document.querySelectorAll('.filter-btn').forEach(btn => {
                if (btn.dataset.filter === status) {
                    btn.className = 'filter-btn px-3.5 py-1.5 rounded-full text-xs font-medium bg-white text-graphite shadow-sm transition-all whitespace-nowrap';
                } else {
                    btn.className = 'filter-btn px-3.5 py-1.5 rounded-full text-xs font-medium text-muted hover:text-graphite transition-all whitespace-nowrap';
                }
            });
            renderLibrary();
        }

        function setView(view) {
            currentView = view;
            const shelfBtn = document.getElementById('view-btn-shelf');
            const gridBtn = document.getElementById('view-btn-grid');
            const shelfContainer = document.getElementById('shelf-view');
            const gridContainer = document.getElementById('grid-view');

            if (view === 'shelf') {
                shelfBtn.className = 'px-3 py-1.5 rounded-full text-xs font-medium bg-white text-graphite shadow-sm flex items-center gap-1.5 transition-all';
                gridBtn.className = 'px-3 py-1.5 rounded-full text-xs font-medium text-muted hover:text-graphite flex items-center gap-1.5 transition-all';
                shelfContainer.classList.remove('hidden');
                gridContainer.classList.add('hidden');
            } else {
                gridBtn.className = 'px-3 py-1.5 rounded-full text-xs font-medium bg-white text-graphite shadow-sm flex items-center gap-1.5 transition-all';
                shelfBtn.className = 'px-3 py-1.5 rounded-full text-xs font-medium text-muted hover:text-graphite flex items-center gap-1.5 transition-all';
                gridContainer.classList.remove('hidden');
                shelfContainer.classList.add('hidden');
            }
            renderLibrary();
        }

        function isLightColor(hex) {
            if (!hex) return false;
            const c = hex.replace('#', '');
            if (c.length !== 6) return false;
            const r = parseInt(c.substr(0, 2), 16);
            const g = parseInt(c.substr(2, 2), 16);
            const b = parseInt(c.substr(4, 2), 16);
            return (r * 299 + g * 587 + b * 114) / 1000 > 165;
        }

        function renderLibrary() {
            const query = document.getElementById('search-input').value.toLowerCase().trim();
            const filtered = books.filter(b => {
                const matchStatus = currentFilter === 'all' || b.status === currentFilter;
                const matchSearch = !query || 
                    (b.title && b.title.toLowerCase().includes(query)) || 
                    (b.author && b.author.toLowerCase().includes(query));
                return matchStatus && matchSearch;
            });

            document.getElementById('books-count').textContent = `${filtered.length} ${getNoun(filtered.length, 'книга', 'книги', 'книг')}`;

            const emptyState = document.getElementById('library-empty');
            const shelfContainer = document.getElementById('shelf-view');
            const gridContainer = document.getElementById('grid-view');

            if (filtered.length === 0) {
                emptyState.classList.remove('hidden');
                shelfContainer.innerHTML = '';
                gridContainer.innerHTML = '';
                return;
            }
            emptyState.classList.add('hidden');

            // 1. Render Realistic Shelf View (Spines)
            const booksPerShelf = window.innerWidth < 640 ? 6 : window.innerWidth < 1024 ? 10 : 14;
            shelfContainer.innerHTML = '';

            for (let i = 0; i < filtered.length; i += booksPerShelf) {
                const chunk = filtered.slice(i, i + booksPerShelf);
                const shelfRow = document.createElement('div');
                shelfRow.className = 'relative';

                const booksRow = document.createElement('div');
                booksRow.className = 'flex items-end gap-1.5 sm:gap-2.5 px-3 sm:px-6 min-h-[260px] overflow-x-auto pb-0';

                chunk.forEach((book, idx) => {
                    const seed = (book.title || '').length + idx;
                    const height = 195 + (seed % 5) * 14; // 195px to 251px
                    const width = 42 + (seed % 4) * 8;    // 42px to 66px
                    const color = book.color || SPINE_PALETTE[seed % SPINE_PALETTE.length];
                    const textColor = isLightColor(color) ? '#1F1E1C' : '#F7F5F0';

                    const spine = document.createElement('div');
                    spine.className = 'book-spine flex flex-col items-center justify-between py-5 px-1 shrink-0 select-none';
                    spine.style.backgroundColor = color;
                    spine.style.color = textColor;
                    spine.style.height = `${height}px`;
                    spine.style.width = `${width}px`;
                    spine.onclick = () => openDetailModal(book.id);

                    spine.innerHTML = `
                        <span class="spine-text text-[10px] opacity-75 truncate max-h-[65px] tracking-wide font-sans">
                            ${escapeHtml(book.author || '')}
                        </span>
                        <span class="spine-text font-serif font-medium text-xs sm:text-sm truncate max-h-[140px] leading-tight">
                            ${escapeHtml(book.title || 'Без названия')}
                        </span>
                    `;
                    booksRow.appendChild(spine);
                });

                const plank = document.createElement('div');
                plank.className = 'shelf-plank w-full';

                shelfRow.appendChild(booksRow);
                shelfRow.appendChild(plank);
                shelfContainer.appendChild(shelfRow);
            }

            // 2. Render Grid View (Cards)
            gridContainer.innerHTML = '';
            filtered.forEach(book => {
                const color = book.color || '#8C5E3C';
                const card = document.createElement('div');
                card.className = 'group bg-white rounded-2xl overflow-hidden border border-graphite/10 shadow-sm hover:shadow-xl transition-all cursor-pointer flex flex-col';
                card.onclick = () => openDetailModal(book.id);

                const starsHtml = renderStarsHtml(book.rating || 0, 'w-3.5 h-3.5');

                card.innerHTML = `
                    <div class="h-3 w-full" style="background-color: ${color}"></div>
                    <div class="p-5 flex-1 flex flex-col justify-between">
                        <div>
                            <div class="flex items-center justify-between mb-3">
                                <span class="text-[10px] uppercase tracking-wider font-medium px-2.5 py-1 rounded-full bg-parchment text-graphite">
                                    ${escapeHtml(book.status || 'В планах')}
                                </span>
                                <div class="flex gap-0.5 text-oak">${starsHtml}</div>
                            </div>
                            <h3 class="font-serif text-lg font-semibold leading-snug text-graphite group-hover:text-oak transition-colors mb-1">
                                ${escapeHtml(book.title)}
                            </h3>
                            <p class="text-sm text-muted">${escapeHtml(book.author)}</p>
                        </div>
                        <div class="mt-4 pt-3 border-t border-graphite/5 flex items-center justify-between text-xs text-muted">
                            <span>${escapeHtml(book.genre || 'Книга')}</span>
                            <span>${book.year || ''}</span>
                        </div>
                    </div>
                `;
                gridContainer.appendChild(card);
            });

            lucide.createIcons();
        }

        function getNoun(number, one, two, five) {
            let n = Math.abs(number) % 100;
            if (n >= 5 && n <= 20) return five;
            n %= 10;
            if (n === 1) return one;
            if (n >= 2 && n <= 4) return two;
            return five;
        }

        function escapeHtml(text) {
            const div = document.createElement('div');
            div.textContent = text;
            return div.innerHTML;
        }

        function renderStarsHtml(rating, sizeClass = 'w-4 h-4') {
            let html = '';
            for (let i = 1; i <= 5; i++) {
                const filled = i <= rating ? 'fill-current' : 'opacity-25';
                html += `<i data-lucide="star" class="${sizeClass} ${filled}"></i>`;
            }
            return html;
        }

        // ==================== AI SCANNER (GEMINI VISION API) ====================
        function openScanModal() {
            document.getElementById('scan-preview-img').classList.add('hidden');
            document.getElementById('scan-placeholder').classList.remove('hidden');
            document.getElementById('scan-status').classList.add('hidden');
            document.getElementById('scan-error').classList.add('hidden');
            document.getElementById('camera-input').value = '';
            document.getElementById('gallery-input').value = '';
            document.getElementById('scan-modal').classList.remove('hidden');
            lucide.createIcons();
        }

        function closeScanModal() {
            document.getElementById('scan-modal').classList.add('hidden');
        }

        async function handleImageSelected(event) {
            const file = event.target.files?.[0];
            if (!file) return;

            const previewImg = document.getElementById('scan-preview-img');
            const placeholder = document.getElementById('scan-placeholder');
            const statusBox = document.getElementById('scan-status');
            const errorBox = document.getElementById('scan-error');

            errorBox.classList.add('hidden');
            statusBox.classList.remove('hidden');

            const reader = new FileReader();
            reader.onload = async (e) => {
                const dataUrl = e.target.result;
                previewImg.src = dataUrl;
                previewImg.classList.remove('hidden');
                placeholder.classList.add('hidden');

                const base64Data = dataUrl.split(',')[1];
                const mimeType = file.type || 'image/jpeg';

                try {
                    const recognized = await recognizeBookSpine(base64Data, mimeType);
                    statusBox.classList.add('hidden');
                    closeScanModal();
                    openBookFormModal(recognized);
                    showToast('Книга распознана! Проверьте данные и сохраните.', 'success');
                } catch (err) {
                    statusBox.classList.add('hidden');
                    errorBox.textContent = 'Не удалось чётко распознать корешок книги. Попробуйте сделать фото ближе или заполните данные вручную.';
                    errorBox.classList.remove('hidden');
                }
            };
            reader.readAsDataURL(file);
        }

        async function recognizeBookSpine(base64Data, mimeType) {
            const apiKey = ""; // Автоматически подставляется в среде предпросмотра
            const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-3-flash-preview:generateContent?key=${apiKey}`;

            const prompt = `Проанализируй это фото корешка книги. Определи точное название книги, автора, предположительный жанр на русском языке и основной цвет корешка в формате HEX (например, #8C5E3C). Верни ответ строго в формате JSON.`;

            const payload = {
                contents: [{
                    role: "user",
                    parts: [
                        { text: prompt },
                        { inlineData: { mimeType, data: base64Data } }
                    ]
                }],
                generationConfig: {
                    responseMimeType: "application/json",
                    responseSchema: {
                        type: "OBJECT",
                        properties: {
                            title: { type: "STRING" },
                            author: { type: "STRING" },
                            genre: { type: "STRING" },
                            color: { type: "STRING" }
                        },
                        required: ["title", "author"]
                    }
                }
            };

            // Retry with exponential backoff
            let delay = 1000;
            for (let attempt = 0; attempt < 3; attempt++) {
                try {
                    const res = await fetch(apiUrl, {
                        method: 'POST',
                        headers: { 'Content-Type': 'application/json' },
                        body: JSON.stringify(payload)
                    });
                    if (!res.ok) throw new Error('API Error');
                    const data = await res.json();
                    const text = data.candidates?.[0]?.content?.parts?.[0]?.text;
                    if (!text) throw new Error('Empty response');
                    return JSON.parse(text);
                } catch (e) {
                    if (attempt === 2) throw e;
                    await new Promise(r => setTimeout(r, delay));
                    delay *= 2;
                }
            }
        }

        // ==================== BOOK FORM & DETAILS MODALS ====================
        function initColorSwatches() {
            const container = document.getElementById('color-swatches');
            container.innerHTML = '';
            SPINE_PALETTE.forEach(hex => {
                const btn = document.createElement('button');
                btn.type = 'button';
                btn.className = 'w-7 h-7 rounded-full border-2 border-transparent transition-transform hover:scale-110 shadow-sm color-swatch';
                btn.style.backgroundColor = hex;
                btn.dataset.color = hex;
                btn.onclick = () => selectColor(hex);
                container.appendChild(btn);
            });
            selectColor(SPINE_PALETTE[0]);
        }

        function selectColor(hex) {
            document.getElementById('book-color').value = hex;
            document.querySelectorAll('.color-swatch').forEach(btn => {
                if (btn.dataset.color.toLowerCase() === (hex || '').toLowerCase()) {
                    btn.classList.add('border-graphite', 'scale-110');
                } else {
                    btn.classList.remove('border-graphite', 'scale-110');
                }
            });
        }

        function initRatingStars() {
            const container = document.getElementById('form-rating-stars');
            container.innerHTML = '';
            for (let i = 1; i <= 5; i++) {
                const btn = document.createElement('button');
                btn.type = 'button';
                btn.className = 'p-1 text-oak transition-transform hover:scale-110';
                btn.innerHTML = `<i data-lucide="star" class="w-6 h-6 rating-star-icon" data-star="${i}"></i>`;
                btn.onclick = () => setFormRating(i);
                container.appendChild(btn);
            }
            lucide.createIcons();
        }

        function setFormRating(val) {
            document.getElementById('book-rating').value = val;
            document.querySelectorAll('.rating-star-icon').forEach(icon => {
                const starNum = parseInt(icon.dataset.star);
                if (starNum <= val) {
                    icon.classList.add('fill-current');
                    icon.classList.remove('opacity-30');
                } else {
                    icon.classList.remove('fill-current');
                    icon.classList.add('opacity-30');
                }
            });
        }

        function openBookFormModal(prefill = null) {
            const modal = document.getElementById('book-form-modal');
            const titleEl = document.getElementById('book-form-title');
            document.getElementById('book-form').reset();
            document.getElementById('book-id').value = '';

            if (prefill && prefill.id) {
                titleEl.textContent = 'Редактировать книгу';
                document.getElementById('book-id').value = prefill.id;
                document.getElementById('book-title').value = prefill.title || '';
                document.getElementById('book-author').value = prefill.author || '';
                document.getElementById('book-year').value = prefill.year || '';
                document.getElementById('book-genre').value = prefill.genre || '';
                document.getElementById('book-status').value = prefill.status || 'В планах';
                document.getElementById('book-note').value = prefill.note || '';
                selectColor(prefill.color || SPINE_PALETTE[0]);
                setFormRating(prefill.rating || 0);
            } else if (prefill) {
                titleEl.textContent = 'Распознанная книга';
                document.getElementById('book-title').value = prefill.title || '';
                document.getElementById('book-author').value = prefill.author || '';
                document.getElementById('book-genre').value = prefill.genre || '';
                selectColor(prefill.color || SPINE_PALETTE[0]);
                setFormRating(0);
            } else {
                titleEl.textContent = 'Добавить книгу на полку';
                selectColor(SPINE_PALETTE[Math.floor(Math.random() * SPINE_PALETTE.length)]);
                setFormRating(0);
            }

            modal.classList.remove('hidden');
            lucide.createIcons();
        }

        function closeBookFormModal() {
            document.getElementById('book-form-modal').classList.add('hidden');
        }

        async function handleSaveBook(e) {
            e.preventDefault();
            if (!currentUser) return;

            const id = document.getElementById('book-id').value;
            const bookData = {
                title: document.getElementById('book-title').value.trim(),
                author: document.getElementById('book-author').value.trim(),
                year: document.getElementById('book-year').value ? parseInt(document.getElementById('book-year').value) : null,
                genre: document.getElementById('book-genre').value.trim(),
                status: document.getElementById('book-status').value,
                color: document.getElementById('book-color').value,
                rating: parseInt(document.getElementById('book-rating').value) || 0,
                note: document.getElementById('book-note').value.trim(),
            };

            const btn = document.getElementById('btn-save-book');
            try {
                btn.disabled = true;
                if (id) {
                    const docRef = doc(db, 'artifacts', appId, 'users', currentUser.uid, 'books', id);
                    await updateDoc(docRef, bookData);
                    showToast('Книга обновлена.', 'success');
                } else {
                    bookData.createdAt = Date.now();
                    const colRef = collection(db, 'artifacts', appId, 'users', currentUser.uid, 'books');
                    await addDoc(colRef, bookData);
                    showToast('Книга поставлена на полку!', 'success');
                }
                closeBookFormModal();
            } catch (error) {
                showToast('Не удалось сохранить книгу.', 'error');
            } finally {
                btn.disabled = false;
            }
        }

        function openDetailModal(bookId) {
            const book = books.find(b => b.id === bookId);
            if (!book) return;
            selectedBookId = bookId;

            const header = document.getElementById('detail-header');
            const color = book.color || '#8C5E3C';
            header.style.backgroundColor = color;
            header.style.color = isLightColor(color) ? '#1F1E1C' : '#FFFFFF';

            document.getElementById('detail-status-badge').textContent = book.status || 'В планах';
            document.getElementById('detail-title').textContent = book.title;
            document.getElementById('detail-author').textContent = book.author;
            document.getElementById('detail-genre').textContent = book.genre || '—';
            document.getElementById('detail-year').textContent = book.year || '—';
            document.getElementById('detail-rating').innerHTML = renderStarsHtml(book.rating || 0, 'w-4 h-4');
            document.getElementById('detail-note').textContent = book.note || 'Заметок пока нет...';

            document.getElementById('book-detail-modal').classList.remove('hidden');
            lucide.createIcons();
        }

        function closeDetailModal() {
            document.getElementById('book-detail-modal').classList.add('hidden');
            selectedBookId = null;
        }

        function editCurrentBook() {
            const book = books.find(b => b.id === selectedBookId);
            if (!book) return;
            closeDetailModal();
            openBookFormModal(book);
        }

        async function deleteCurrentBook() {
            if (!currentUser || !selectedBookId) return;
            try {
                const docRef = doc(db, 'artifacts', appId, 'users', currentUser.uid, 'books', selectedBookId);
                await deleteDoc(docRef);
                closeDetailModal();
                showToast('Книга убрана с полки.', 'info');
            } catch (error) {
                showToast('Ошибка при удалении книги.', 'error');
            }
        }
    </script>
</body>
</html>
