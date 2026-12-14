<!DOCTYPE html>
<html lang="ky">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Кыргызстан Географиясы — Seterra Тренажёр</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        * {
            box-sizing: border-box;
        }
        html, body {
            height: 100%;
            margin: 0;
            padding: 0;
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Inter, Arial, sans-serif;
            background-color: #f1f5f9;
            color: #0f172a;
            user-select: none;
            -webkit-user-select: none;
            overflow: hidden;
        }
        .font-mono-timer {
            font-variant-numeric: tabular-nums;
            font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
        }

        /* Картографический фон SVG */
        .map-canvas {
            background: radial-gradient(circle at 50% 50%, #eef5f9 0%, #dce8f2 100%);
            touch-action: none;
        }

        /* Мигающий красный маркер после 3 ошибок (Seterra) */
        @keyframes seterraRedPulse {
            0%, 100% {
                transform: scale(1.3);
                fill: #ef4444;
                stroke: #7f1d1d;
                filter: drop-shadow(0 0 8px rgba(239, 68, 68, 0.95));
            }
            50% {
                transform: scale(0.95);
                fill: #fca5a5;
                stroke: #ef4444;
                filter: drop-shadow(0 0 2px rgba(239, 68, 68, 0.5));
            }
        }
        .hint-pulse-pin {
            transform-box: fill-box;
            transform-origin: center;
            animation: seterraRedPulse 0.7s infinite ease-in-out;
        }

        /* Выделение целевого маркера в режимах Quiz и Type */
        @keyframes targetCyanPulse {
            0%, 100% {
                transform: scale(1.35);
                fill: #06b6d4;
                stroke: #ffffff;
                filter: drop-shadow(0 0 9px rgba(6, 182, 212, 0.95));
            }
            50% {
                transform: scale(1.05);
                fill: #facc15;
                stroke: #0f172a;
                filter: drop-shadow(0 0 4px rgba(250, 204, 21, 0.8));
            }
        }
        .target-pulse-pin {
            transform-box: fill-box;
            transform-origin: center;
            animation: targetCyanPulse 0.95s infinite ease-in-out;
        }

        /* Всплывающая подсказка у курсора */
        @keyframes floatUpFade {
            0% {
                opacity: 1;
                transform: translate(-50%, 0) scale(0.95);
            }
            75% {
                opacity: 1;
                transform: translate(-50%, -22px) scale(1);
            }
            100% {
                opacity: 0;
                transform: translate(-50%, -32px) scale(0.98);
            }
        }
        .floating-feedback {
            animation: floatUpFade 1.15s cubic-bezier(0.16, 1, 0.3, 1) forwards;
            pointer-events: none;
        }

        /* Интерактивные маркеры и реки */
        .geo-pin-group {
            cursor: pointer;
        }
        .geo-pin-group:hover .pin-circle {
            transform: scale(1.35);
            filter: drop-shadow(0 2px 5px rgba(15, 23, 42, 0.45));
        }
        .pin-circle {
            transform-box: fill-box;
            transform-origin: center;
            transition: transform 0.14s ease, fill 0.2s ease, stroke 0.2s ease;
        }
        .river-segment {
            transition: stroke 0.2s ease, stroke-width 0.15s ease, opacity 0.2s ease;
        }
        .geo-pin-group:hover .river-segment {
            stroke-width: 5.5px;
            opacity: 1;
        }

        /* Скрытие полос прокрутки у вкладок */
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }
    </style>
</head>
<body class="h-screen w-screen flex flex-col overflow-hidden bg-slate-100 text-slate-900">

    <!-- ВЕРХНЯЯ ПАНЕЛЬ УПРАВЛЕНИЯ SETERRA -->
    <header class="bg-white border-b border-slate-200 shadow-sm shrink-0 z-30">
        <!-- 1-я строка: Бренд, переключение режимов и язык -->
        <div class="max-w-7xl mx-auto px-3 py-1.5 flex items-center justify-between gap-2 border-b border-slate-100">
            <div class="flex items-center gap-2 min-w-0">
                <div class="w-8 h-8 rounded-lg bg-gradient-to-br from-red-600 to-amber-500 text-white font-black text-sm flex items-center justify-center shadow-sm shrink-0">
                    KG
                </div>
                <div class="truncate">
                    <h1 id="app-title" class="text-sm sm:text-base font-extrabold text-slate-900 leading-tight truncate">
                        Кыргызстан Географиясы — Seterra
                    </h1>
                    <p id="app-subtitle" class="text-[11px] text-slate-500 hidden sm:block truncate">
                        Б. Сайдиновдун атласы: Көлдөр • Мөңгүлөр • Суу сактагычтар • Дарыялар
                    </p>
                </div>
            </div>

            <!-- Переключатель 4 режимов игры -->
            <div class="flex items-center bg-slate-100 p-1 rounded-xl border border-slate-200 overflow-x-auto no-scrollbar shrink-0">
                <button id="mode-pin" onclick="setGameMode('pin')" class="mode-btn whitespace-nowrap px-2.5 py-1 rounded-lg text-xs font-bold transition bg-white text-blue-700 shadow-sm cursor-pointer">
                    📍 Картадан тап (Pin)
                </button>
                <button id="mode-choice" onclick="setGameMode('choice')" class="mode-btn whitespace-nowrap px-2.5 py-1 rounded-lg text-xs font-semibold transition text-slate-600 hover:text-slate-900 cursor-pointer">
                    🔘 4 вариант (Quiz)
                </button>
                <button id="mode-type" onclick="setGameMode('type')" class="mode-btn whitespace-nowrap px-2.5 py-1 rounded-lg text-xs font-semibold transition text-slate-600 hover:text-slate-900 cursor-pointer">
                    ⌨️ Атын жаз (Type)
                </button>
                <button id="mode-learn" onclick="setGameMode('learn')" class="mode-btn whitespace-nowrap px-2.5 py-1 rounded-lg text-xs font-semibold transition text-slate-600 hover:text-slate-900 cursor-pointer">
                    📖 Окуу (Learn)
                </button>
            </div>

            <!-- Переключатель языка (Кыргызча / Русский) -->
            <button onclick="toggleLanguage()" class="px-2.5 py-1.5 rounded-xl bg-slate-100 hover:bg-slate-200 border border-slate-200 text-xs font-bold text-slate-800 transition shrink-0 cursor-pointer">
                <span id="lang-btn-desktop" class="hidden sm:inline">🇰🇬 Кыргызча</span>
                <span id="lang-btn-mobile" class="sm:hidden">КЫР</span>
            </button>
        </div>

        <!-- 2-я строка: Вкладки 5 карт атласа -->
        <div class="max-w-7xl mx-auto px-3 py-1.5 flex items-center gap-1.5 overflow-x-auto no-scrollbar bg-slate-50/80">
            <span id="cat-label" class="text-[11px] font-bold uppercase tracking-wider text-slate-400 mr-1 shrink-0">Карта:</span>
            <button data-cat="lakes" onclick="setCategory('lakes')" class="cat-btn whitespace-nowrap px-3 py-1 rounded-full text-xs font-bold transition bg-blue-600 text-white shadow-sm cursor-pointer">
                💧 Ири көлдөр (26)
            </button>
            <button data-cat="glaciers" onclick="setCategory('glaciers')" class="cat-btn whitespace-nowrap px-3 py-1 rounded-full text-xs font-semibold transition bg-white text-slate-700 border border-slate-200 hover:bg-slate-100 cursor-pointer">
                ❄️ Ири мөңгүлөр (21)
            </button>
            <button data-cat="reservoirs" onclick="setCategory('reservoirs')" class="cat-btn whitespace-nowrap px-3 py-1 rounded-full text-xs font-semibold transition bg-white text-slate-700 border border-slate-200 hover:bg-slate-100 cursor-pointer">
                🏗️ Суу сактагычтар (20)
            </button>
            <button data-cat="rivers" onclick="setCategory('rivers')" class="cat-btn whitespace-nowrap px-3 py-1 rounded-full text-xs font-semibold transition bg-white text-slate-700 border border-slate-200 hover:bg-slate-100 cursor-pointer">
                〰️ Ири дарыялар (49)
            </button>
            <button data-cat="all" onclick="setCategory('all')" class="cat-btn whitespace-nowrap px-3 py-1 rounded-full text-xs font-semibold transition bg-white text-slate-700 border border-slate-200 hover:bg-slate-100 cursor-pointer">
                🌍 Жалпы тест (116)
            </button>
        </div>

        <!-- 3-я строка: Живой HUD-баннер Seterra (Задание + Прогресс + Точность + Таймер + Кнопки) -->
        <div class="bg-slate-900 text-white px-3 py-2">
            <div class="max-w-7xl mx-auto flex flex-wrap items-center justify-between gap-2">
                <!-- Баннер целевого задания -->
                <div class="flex items-center gap-2 min-w-0 flex-1">
                    <span id="prompt-badge" class="px-2 py-0.5 rounded-md bg-blue-600 text-blue-50 text-xs font-bold uppercase tracking-wide shrink-0">
                        Басыңыз:
                    </span>
                    <div id="prompt-text" class="text-base sm:text-xl font-extrabold text-amber-300 tracking-tight truncate">
                        Ысык-Көл?
                    </div>
                </div>

                <!-- Метрики Seterra и быстрые кнопки -->
                <div class="flex items-center gap-2 sm:gap-3 shrink-0">
                    <!-- Прогресс -->
                    <div class="bg-slate-800 px-2.5 py-1 rounded-lg border border-slate-700 text-center">
                        <div class="text-[9px] uppercase text-slate-400 font-bold leading-none">Прогресс</div>
                        <div id="hud-progress" class="font-mono-timer text-xs sm:text-sm font-bold text-white mt-0.5">0 / 26</div>
                    </div>

                    <!-- Точность % -->
                    <div class="bg-slate-800 px-2.5 py-1 rounded-lg border border-slate-700 text-center">
                        <div id="hud-acc-title" class="text-[9px] uppercase text-slate-400 font-bold leading-none">Тактык</div>
                        <div id="hud-score" class="font-mono-timer text-xs sm:text-sm font-bold text-emerald-400 mt-0.5">100%</div>
                    </div>

                    <!-- Таймер -->
                    <div class="bg-slate-800 px-2.5 py-1 rounded-lg border border-slate-700 text-center">
                        <div id="hud-time-title" class="text-[9px] uppercase text-slate-400 font-bold leading-none">Убакыт</div>
                        <div id="hud-timer" class="font-mono-timer text-xs sm:text-sm font-bold text-sky-300 mt-0.5">00:00</div>
                    </div>

                    <!-- Показать/скрыть все подписи -->
                    <button id="btn-show-labels" onclick="toggleShowAllLabels()" title="Баарын көрсөтүү / Показать названия" class="px-2.5 py-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 border border-slate-700 text-xs font-bold text-slate-200 transition cursor-pointer">
                        🏷️ <span id="labels-toggle-text" class="hidden md:inline">Аталыштар</span>
                    </button>

                    <!-- Переключатель звука -->
                    <button onclick="toggleSound()" title="Үн / Звук" class="w-8 h-8 rounded-lg bg-slate-800 hover:bg-slate-700 border border-slate-700 flex items-center justify-center text-sm transition cursor-pointer">
                        <span class="sound-icon">🔊</span>
                    </button>

                    <!-- Легенда -->
                    <button onclick="toggleLegend()" title="Легенда" class="w-8 h-8 rounded-lg bg-slate-800 hover:bg-slate-700 border border-slate-700 flex items-center justify-center text-xs font-extrabold text-amber-300 transition cursor-pointer">
                        ?
                    </button>

                    <!-- Кнопка Рестарт -->
                    <button onclick="restartQuiz()" class="px-3 py-1.5 rounded-lg bg-rose-600 hover:bg-rose-500 active:bg-rose-700 text-white text-xs font-bold shadow-sm transition cursor-pointer">
                        ↻ <span id="restart-label">Кайра</span>
                    </button>
                </div>
            </div>
        </div>
    </header>

    <!-- ОСНОВНАЯ ОБЛАСТЬ ИНТЕРАКТИВНОЙ КАРТЫ (занимает всю оставшуюся высоту экрана) -->
    <main class="flex-1 relative w-full h-full overflow-hidden p-1.5 sm:p-2.5 flex items-center justify-center">
        <div class="relative w-full h-full max-w-7xl rounded-2xl overflow-hidden shadow-lg border border-slate-300 map-canvas">

            <!-- ВЕКТОРНАЯ КАРТА КЫРГЫЗСТАНА (1100x580) В СТИЛЕ АТЛАСА Б. САЙДИНОВА -->
            <svg id="kyrgyzstan-svg" viewBox="0 0 1100 580" class="w-full h-full block" preserveAspectRatio="xMidYMid meet">
                <defs>
                    <filter id="atlasShadow" x="-4%" y="-4%" width="108%" height="108%">
                        <feDropShadow dx="0" dy="4" stdDeviation="5" flood-color="#2c1810" flood-opacity="0.28"/>
                    </filter>

                    <linearGradient id="kyrgyzReliefGrad" x1="15%" y1="10%" x2="85%" y2="85%">
                        <stop offset="0%" stop-color="#f3cbb8"/>
                        <stop offset="35%" stop-color="#eab39e"/>
                        <stop offset="70%" stop-color="#e39f89"/>
                        <stop offset="100%" stop-color="#dc937c"/>
                    </linearGradient>

                    <pattern id="atlasHatch" width="14" height="14" patternUnits="userSpaceOnUse" patternTransform="rotate(-28)">
                        <line x1="0" y1="3" x2="0" y2="11" stroke="#7c3a2d" stroke-width="0.65" stroke-opacity="0.18"/>
                        <line x1="7" y1="0" x2="7" y2="9" stroke="#7c3a2d" stroke-width="0.5" stroke-opacity="0.13"/>
                    </pattern>

                    <!-- Детализированный контур Кыргызстана -->
                    <path id="kg-border-path" d="
                        M 438,118 L 446,105 L 456,96 L 470,92 L 484,94 L 496,102 L 510,112 L 524,119 L 538,125 L 554,132
                        L 570,136 L 586,134 L 602,128 L 618,125 L 636,129 L 654,131 L 672,126 L 690,122 L 710,121 L 730,123
                        L 750,125 L 772,125 L 794,126 L 816,128 L 838,131 L 860,132 L 882,129 L 902,125 L 920,127 L 936,136
                        L 952,148 L 968,162 L 984,174 L 1002,184 L 1020,192 L 1038,200 L 1054,209 L 1068,218 L 1076,227 L 1066,236
                        L 1050,242 L 1034,248 L 1020,256 L 1006,265 L 992,272 L 976,278 L 960,286 L 944,296 L 928,306 L 912,315
                        L 894,324 L 876,334 L 858,344 L 840,354 L 822,363 L 802,371 L 782,378 L 762,384 L 742,388 L 722,392
                        L 702,398 L 684,406 L 668,415 L 654,424 L 642,435 L 630,446 L 616,452 L 598,452 L 580,448 L 562,445
                        L 544,447 L 526,452 L 510,458 L 494,466 L 478,476 L 464,488 L 450,500 L 434,510 L 416,518 L 398,522
                        L 380,524 L 362,526 L 344,530 L 328,536 L 314,542 L 302,538 L 292,528 L 280,518 L 266,512 L 250,510
                        L 234,512 L 220,518 L 206,526 L 192,532 L 176,532 L 160,528 L 144,524 L 128,522 L 112,520 L 96,522
                        L 80,526 L 64,528 L 48,524 L 34,516 L 24,504 L 22,490 L 28,476 L 38,464 L 52,456 L 68,452
                        L 86,448 L 104,444 L 120,438 L 134,430 L 146,422 L 158,416 L 172,414 L 186,418 L 196,426 L 204,436
                        L 214,440 L 224,432 L 228,418 L 234,404 L 244,394 L 258,386 L 272,378 L 284,368 L 294,356 L 298,342
                        L 292,328 L 280,318 L 266,312 L 252,310 L 238,314 L 226,320 L 214,316 L 202,306 L 188,298 L 172,292
                        L 156,288 L 140,284 L 124,278 L 112,268 L 108,256 L 116,244 L 128,232 L 142,220 L 156,208 L 168,194
                        L 178,178 L 184,162 L 192,148 L 204,140 L 220,138 L 236,142 L 252,146 L 268,148 L 286,150 L 304,154
                        L 322,160 L 340,166 L 358,170 L 376,174 L 394,176 L 410,172 L 420,160 L 426,144 L 432,130 Z
                    "/>

                    <clipPath id="kg-clip">
                        <use href="#kg-border-path"/>
                    </clipPath>
                </defs>

                <g id="viewport-group" transform="translate(0,0) scale(1)">
                    <!-- СЛОЙ 0: Внешний фон и сопредельные государства -->
                    <g id="neighbors-layer" class="pointer-events-none select-none">
                        <rect x="-250" y="-150" width="1600" height="880" fill="#e6edf2"/>
                        <g stroke="#5b9bd5" stroke-width="1.25" fill="none" opacity="0.55">
                            <path d="M 304,352 Q 252,374 195,388 Q 132,398 65,412 L 5,428"/>
                            <path d="M 294,356 Q 245,365 190,375"/>
                            <path d="M 210,308 Q 185,342 155,392"/>
                            <path d="M 165,290 Q 145,335 125,396"/>
                            <path d="M 118,440 Q 108,420 98,405"/>
                            <path d="M 78,450 Q 68,428 55,415"/>
                            <path d="M 438,118 Q 385,95 320,82 Q 245,72 160,68 L 40,62"/>
                            <path d="M 415,172 Q 375,135 335,85"/>
                            <path d="M 192,148 Q 158,112 122,72 L 85,30"/>
                            <path d="M 180,175 Q 135,142 90,108"/>
                            <path d="M 858,344 Q 910,382 975,415 L 1060,448"/>
                            <path d="M 742,388 Q 795,432 865,472 L 945,510"/>
                            <path d="M 984,174 Q 1025,148 1075,125"/>
                        </g>

                        <!-- Кайраккумское водохранилище слева для узнаваемости атласа -->
                        <path d="M 48,412 Q 72,402 96,404 Q 92,416 66,422 Q 46,422 48,412 Z" fill="#1d6fb8" stroke="#1e293b" stroke-width="0.8" opacity="0.85"/>

                        <!-- Подписи соседних стран -->
                        <text id="neighbor-kz" x="58" y="96" fill="#475569" font-size="20" font-weight="700" opacity="0.72">Казакстан</text>
                        <text id="neighbor-uz" x="26" y="338" fill="#475569" font-size="20" font-weight="700" opacity="0.72">Өзбекстан</text>
                        <text id="neighbor-tj" x="42" y="556" fill="#475569" font-size="20" font-weight="700" opacity="0.72">Тажикстан</text>
                        <text id="neighbor-cn" x="935" y="458" fill="#475569" font-size="19" font-weight="700" opacity="0.68">Кытай</text>
                    </g>

                    <!-- СЛОЙ 1: Территория Кыргызстана и горные хребты -->
                    <g id="country-base">
                        <use href="#kg-border-path" fill="url(#kyrgyzReliefGrad)" filter="url(#atlasShadow)"/>
                        <use href="#kg-border-path" fill="url(#atlasHatch)" class="pointer-events-none"/>

                        <g clip-path="url(#kg-clip)" class="pointer-events-none">
                            <!-- Гребни хребтов -->
                            <g fill="none" stroke-linecap="round">
                                <!-- Күнгөй Ала-Тоо -->
                                <path d="M 655,146 Q 745,136 865,142" stroke="#8f4535" stroke-width="9" opacity="0.22"/>
                                <path d="M 655,146 Q 745,136 865,142" stroke="#fff5f0" stroke-width="1.5" stroke-dasharray="6 4" opacity="0.5"/>
                                <!-- Тескей Ала-Тоо -->
                                <path d="M 645,218 Q 755,222 885,204" stroke="#8f4535" stroke-width="11" opacity="0.25"/>
                                <path d="M 645,218 Q 755,222 885,204" stroke="#fff5f0" stroke-width="1.7" stroke-dasharray="7 4" opacity="0.5"/>
                                <!-- Кыргыз Ала-Тоо -->
                                <path d="M 275,166 Q 415,172 565,178" stroke="#8f4535" stroke-width="10" opacity="0.24"/>
                                <path d="M 275,166 Q 415,172 565,178" stroke="#fff5f0" stroke-width="1.5" stroke-dasharray="6 4" opacity="0.48"/>
                                <!-- Талас Ала-Тоо -->
                                <path d="M 195,205 Q 295,215 395,218" stroke="#8f4535" stroke-width="9" opacity="0.22"/>
                                <!-- Ферганский хребет -->
                                <path d="M 385,255 Q 435,315 475,388" stroke="#8f4535" stroke-width="11" opacity="0.25"/>
                                <path d="M 385,255 Q 435,315 475,388" stroke="#fff5f0" stroke-width="1.5" stroke-dasharray="6 4" opacity="0.48"/>
                                <!-- Какшаал-Тоо -->
                                <path d="M 555,432 Q 715,392 885,318 L 1035,232" stroke="#7c3526" stroke-width="12" opacity="0.28"/>
                                <path d="M 555,432 Q 715,392 885,318 L 1035,232" stroke="#fff5f0" stroke-width="1.7" stroke-dasharray="8 4" opacity="0.5"/>
                                <!-- Алайский и Чоң-Алайский хребты -->
                                <path d="M 165,465 Q 295,455 435,442" stroke="#8f4535" stroke-width="9" opacity="0.22"/>
                                <path d="M 175,518 Q 295,505 425,495" stroke="#7c3526" stroke-width="11" opacity="0.28"/>
                            </g>

                            <!-- Фоновая капиллярная сеть притоков -->
                            <g stroke="#1e5fa8" stroke-width="0.6" fill="none" opacity="0.42">
                                <path d="M 795,245 L 775,268 M 820,255 L 792,272 M 745,242 L 732,275 M 715,240 L 705,278 M 685,236 L 675,278"/>
                                <path d="M 645,242 L 642,285 M 615,248 L 615,288 M 585,254 L 588,292 M 552,292 L 548,312 M 518,296 L 512,328"/>
                                <path d="M 485,302 L 475,338 M 452,304 L 438,342 M 415,285 L 402,315 M 378,268 L 365,295"/>
                                <path d="M 412,188 L 432,208 M 455,188 L 468,215 M 495,205 L 485,232 M 528,215 L 512,236"/>
                                <path d="M 645,148 L 622,162 M 595,138 L 582,155 M 562,138 L 555,162 M 538,136 L 535,165 M 512,132 L 510,165 M 488,125 L 486,162"/>
                                <path d="M 345,178 L 325,192 M 315,172 L 302,192 M 282,168 L 274,188 M 252,165 L 246,184"/>
                                <path d="M 432,345 L 405,365 M 458,365 L 432,385 M 468,395 L 442,405 M 418,415 L 402,438 M 385,422 L 375,448"/>
                                <path d="M 332,435 L 325,458 M 288,445 L 282,472 M 235,455 L 230,482 M 185,458 L 180,488 M 138,458 L 132,488"/>
                                <path d="M 605,358 L 622,382 M 645,355 L 662,378 M 685,348 L 702,372 M 725,338 L 742,362"/>
                            </g>
                        </g>

                        <!-- Государственная граница Кыргызстана -->
                        <use href="#kg-border-path" fill="none" stroke="#2d1914" stroke-width="2.4" stroke-linejoin="round"/>
                    </g>

                    <!-- СЛОЙ 2: Базовые крупные водоёмы и главные водные артерии -->
                    <g id="base-hydrology" class="pointer-events-none">
                        <g stroke="#1d5fb8" stroke-width="1.6" fill="none" stroke-linecap="round" opacity="0.55">
                            <path d="M 812,266 Q 725,278 645,288 T 492,306 Q 422,295 352,272 L 302,342"/>
                            <path d="M 642,216 Q 666,196 650,174 Q 592,152 515,136 L 438,118"/>
                            <path d="M 358,196 Q 292,188 228,178 L 184,162"/>
                            <path d="M 465,402 Q 412,408 358,402 L 294,385"/>
                            <path d="M 612,384 Q 688,384 765,368 L 835,342"/>
                            <path d="M 992,196 Q 958,238 925,278 L 892,315"/>
                            <path d="M 242,225 Q 198,252 152,282"/>
                            <path d="M 372,492 Q 295,498 225,498"/>
                        </g>

                        <!-- Ысык-Көл -->
                        <path d="M 686,186 Q 715,166 778,160 Q 845,156 896,166 L 916,162 L 904,173 L 918,178 L 898,184 Q 875,204 805,208 Q 732,208 686,186 Z"
                              fill="#0369a1" stroke="#0f172a" stroke-width="1.1"/>
                        <!-- Соң-Көл -->
                        <path d="M 564,270 Q 582,262 600,271 Q 598,288 580,290 Q 562,286 564,270 Z"
                              fill="#0369a1" stroke="#0f172a" stroke-width="0.95"/>
                        <!-- Чатыр-Көл -->
                        <path d="M 556,396 Q 574,388 590,396 Q 586,409 570,409 Q 554,407 556,396 Z"
                              fill="#0369a1" stroke="#0f172a" stroke-width="0.95"/>
                        <!-- Токтогул -->
                        <path d="M 332,266 Q 352,257 370,268 Q 364,282 344,280 Q 330,275 332,266 Z"
                              fill="#0369a1" stroke="#0f172a" stroke-width="0.95"/>
                        <!-- Орто-Токой -->
                        <path d="M 654,230 Q 664,226 672,232 Q 668,240 658,239 Z"
                              fill="#0369a1" stroke="#0f172a" stroke-width="0.8"/>
                        <!-- Киров -->
                        <path d="M 222,180 Q 232,176 239,182 Q 234,189 224,188 Z"
                              fill="#0369a1" stroke="#0f172a" stroke-width="0.8"/>
                        <!-- Кемпир-Абад -->
                        <path d="M 366,410 Q 378,405 386,412 Q 380,420 368,419 Z"
                              fill="#0369a1" stroke="#0f172a" stroke-width="0.8"/>
                        <!-- Сары-Челек -->
                        <path d="M 260,276 Q 266,272 270,278 Q 267,288 261,287 Z"
                              fill="#0369a1" stroke="#0f172a" stroke-width="0.8"/>
                    </g>

                    <!-- СЛОЙ 3: Интерактивные реки -->
                    <g id="layer-rivers"></g>

                    <!-- СЛОЙ 4: Интерактивные маркеры-пины -->
                    <g id="layer-pins"></g>

                    <!-- СЛОЙ 5: Подписи объектов -->
                    <g id="layer-labels" class="pointer-events-none"></g>

                    <!-- СЛОЙ 6: Красная стрелка-подсказка после 3 ошибок -->
                    <g id="hint-arrow-layer" class="pointer-events-none hidden">
                        <circle cx="0" cy="0" r="14" fill="none" stroke="#ef4444" stroke-width="2.5" stroke-dasharray="4 3"/>
                        <path d="M -30,-30 L -8,-8 M -20,-8 L -8,-8 L -8,-20" stroke="#dc2626" stroke-width="3.6" stroke-linecap="round" stroke-linejoin="round" fill="none" />
                    </g>
                </g>
            </svg>

            <!-- Слой всплывающих подсказок при ошибочных кликах -->
            <div id="floating-layer" class="absolute inset-0 pointer-events-none overflow-hidden"></div>

            <!-- Кнопки масштабирования и панорамирования -->
            <div class="absolute bottom-3 right-3 flex flex-col gap-1.5 bg-white/95 backdrop-blur p-1.5 rounded-xl border border-slate-300 shadow-md z-10">
                <button onclick="zoomMap(1.3)" title="Приблизить" class="w-8 h-8 rounded-lg bg-slate-100 hover:bg-slate-200 active:bg-slate-300 font-extrabold text-slate-800 flex items-center justify-center transition cursor-pointer">
                    +
                </button>
                <button onclick="zoomMap(0.77)" title="Отдалить" class="w-8 h-8 rounded-lg bg-slate-100 hover:bg-slate-200 active:bg-slate-300 font-extrabold text-slate-800 flex items-center justify-center transition cursor-pointer">
                    −
                </button>
                <button onclick="resetZoom()" title="Сбросить вид" class="w-8 h-8 rounded-lg bg-slate-100 hover:bg-slate-200 active:bg-slate-300 text-xs font-extrabold text-slate-800 flex items-center justify-center transition cursor-pointer">
                    ⟲
                </button>
            </div>

            <!-- ПАНЕЛЬ РЕЖИМА 2: 4 ВАРИАНТА (Quiz) -->
            <div id="choice-mode-panel" class="hidden absolute bottom-3 left-1/2 -translate-x-1/2 w-[94%] max-w-xl bg-white/95 backdrop-blur-md p-3 rounded-2xl border-2 border-cyan-500 shadow-xl z-20">
                <div id="choice-subtitle" class="text-[11px] font-bold text-cyan-700 uppercase tracking-wider mb-2 text-center">
                    Белгиленген объектти тандаңыз:
                </div>
                <div id="choice-buttons-grid" class="grid grid-cols-2 gap-2"></div>
            </div>

            <!-- ПАНЕЛЬ РЕЖИМА 3: ВВОД НАЗВАНИЯ (Type) -->
            <div id="type-mode-panel" class="hidden absolute bottom-3 left-1/2 -translate-x-1/2 w-[94%] max-w-md bg-white/95 backdrop-blur-md p-3 rounded-2xl border-2 border-cyan-500 shadow-xl z-20">
                <div class="flex items-center justify-between mb-1.5">
                    <span id="type-subtitle" class="text-[11px] font-bold text-cyan-700 uppercase tracking-wider">Аталышын жазыңыз:</span>
                    <div class="flex items-center gap-1">
                        <button type="button" onclick="insertKyrgyzChar('Ө')" class="px-2 py-0.5 rounded bg-slate-200 hover:bg-slate-300 text-xs font-extrabold text-slate-800 cursor-pointer">Ө</button>
                        <button type="button" onclick="insertKyrgyzChar('Ү')" class="px-2 py-0.5 rounded bg-slate-200 hover:bg-slate-300 text-xs font-extrabold text-slate-800 cursor-pointer">Ү</button>
                        <button type="button" onclick="insertKyrgyzChar('Ң')" class="px-2 py-0.5 rounded bg-slate-200 hover:bg-slate-300 text-xs font-extrabold text-slate-800 cursor-pointer">Ң</button>
                        <button type="button" onclick="skipTypeQuestion()" id="btn-skip-type" class="ml-1.5 text-xs font-semibold text-slate-400 hover:text-rose-600 transition cursor-pointer">
                            Өткөрүү →
                        </button>
                    </div>
                </div>
                <div class="flex gap-2">
                    <input id="type-input" type="text" autocomplete="off" placeholder="Мисалы: Ысык-Көл..."
                           class="w-full px-3.5 py-2 rounded-xl border border-slate-300 focus:border-cyan-500 focus:ring-2 focus:ring-cyan-200 outline-none text-sm font-bold text-slate-800" />
                    <button type="button" onclick="submitTypeAnswer()" class="px-4 py-2 rounded-xl bg-blue-600 hover:bg-blue-700 text-white text-sm font-bold transition shrink-0 cursor-pointer">
                        ОК
                    </button>
                </div>
                <div id="type-suggestions" class="mt-2 max-h-24 overflow-y-auto flex flex-wrap gap-1.5"></div>
            </div>

            <!-- КАРТОЧКА РЕЖИМА 4: ОБУЧЕНИЕ (Learn) -->
            <div id="learn-info-card" class="hidden absolute top-3 left-3 max-w-xs bg-white/95 backdrop-blur-md p-3.5 rounded-2xl border border-slate-200 shadow-xl z-20">
                <div class="flex items-start justify-between gap-2">
                    <div>
                        <span id="learn-cat-badge" class="inline-block text-[10px] font-bold uppercase tracking-wider px-2 py-0.5 rounded-full bg-blue-100 text-blue-800 mb-1">
                            Ири көлдөр
                        </span>
                        <h3 id="learn-title" class="text-base font-extrabold text-slate-900 leading-snug">
                            Ысык-Көл
                        </h3>
                        <p id="learn-alt-name" class="text-xs text-slate-500 mt-0.5">
                            Озеро Иссык-Куль
                        </p>
                    </div>
                    <button onclick="closeLearnCard()" class="text-slate-400 hover:text-slate-700 font-bold text-lg leading-none p-1 cursor-pointer">
                        ×
                    </button>
                </div>
            </div>

            <!-- ВСПЛЫВАЮЩАЯ ЛЕГЕНДА -->
            <div id="legend-popover" class="hidden absolute top-3 right-3 w-64 bg-white/95 backdrop-blur-md p-3.5 rounded-2xl border border-slate-200 shadow-xl z-20 text-xs">
                <div class="flex items-center justify-between pb-2 mb-2 border-b border-slate-100">
                    <span class="font-bold text-slate-800">Шарттуу белгилер / Легенда</span>
                    <button onclick="toggleLegend()" class="text-slate-400 hover:text-slate-700 font-bold cursor-pointer">✕</button>
                </div>
                <div class="space-y-1.5 text-slate-600">
                    <div class="font-semibold text-slate-700">Seterra түстөрү (Точность):</div>
                    <div class="flex items-center gap-2"><span class="w-3 h-3 rounded-full bg-[#22c55e] border border-slate-800"></span> 1-аракетте (С 1-й попытки)</div>
                    <div class="flex items-center gap-2"><span class="w-3 h-3 rounded-full bg-[#eab308] border border-slate-800"></span> 2-аракетте (Со 2-й попытки)</div>
                    <div class="flex items-center gap-2"><span class="w-3 h-3 rounded-full bg-[#f97316] border border-slate-800"></span> 3-аракетте (С 3-й попытки)</div>
                    <div class="flex items-center gap-2"><span class="w-3 h-3 rounded-full bg-[#ef4444] border border-slate-800"></span> 3+ ката (После 3 ошибок)</div>
                    <div class="pt-2 mt-2 border-t border-slate-100 space-y-1">
                        <div class="font-semibold text-slate-700">Жалпы тест (типы объектов):</div>
                        <div class="flex items-center gap-2"><span class="w-3 h-3 rounded-full bg-sky-200 border-2 border-blue-700"></span> Көлдөр (Озёра)</div>
                        <div class="flex items-center gap-2"><span class="w-3 h-3 rounded-full bg-cyan-100 border-2 border-teal-700"></span> Мөңгүлөр (Ледники)</div>
                        <div class="flex items-center gap-2"><span class="w-3 h-3 rounded-full bg-indigo-200 border-2 border-indigo-800"></span> Суу сактагычтар (Вдхр.)</div>
                        <div class="flex items-center gap-2"><span class="w-4 h-1 rounded bg-blue-600"></span> Дарыялар (Реки)</div>
                    </div>
                </div>
            </div>

        </div>
    </main>

    <!-- ИТОГОВОЕ МОДАЛЬНОЕ ОКНО РЕЗУЛЬТАТОВ -->
    <div id="summary-modal" class="hidden fixed inset-0 bg-slate-900/60 backdrop-blur-sm z-50 flex items-center justify-center p-4">
        <div class="bg-white rounded-3xl max-w-md w-full p-6 shadow-2xl border border-slate-100">
            <div class="text-center">
                <div class="w-16 h-16 mx-auto rounded-2xl bg-amber-100 text-amber-600 flex items-center justify-center text-3xl mb-3 shadow-inner">
                    🏆
                </div>
                <h2 id="summary-title" class="text-2xl font-extrabold text-slate-900">Тест аяктады!</h2>
                <p id="summary-subtitle" class="text-sm text-slate-500 mt-1">Кыргызстандын физикалык географиясы</p>
            </div>

            <div class="grid grid-cols-2 gap-3 my-5">
                <div class="bg-slate-50 rounded-2xl p-3.5 text-center border border-slate-200">
                    <div id="summary-acc-label" class="text-xs font-bold text-slate-400 uppercase">Тактык / Точность</div>
                    <div id="summary-accuracy" class="text-2xl font-extrabold text-emerald-600 font-mono-timer mt-0.5">100%</div>
                </div>
                <div class="bg-slate-50 rounded-2xl p-3.5 text-center border border-slate-200">
                    <div id="summary-time-label" class="text-xs font-bold text-slate-400 uppercase">Убакыт / Время</div>
                    <div id="summary-time" class="text-2xl font-extrabold text-slate-800 font-mono-timer mt-0.5">00:32</div>
                </div>
            </div>

            <div class="bg-slate-50 rounded-2xl p-3.5 border border-slate-200 mb-5 text-xs space-y-2">
                <div class="flex justify-between items-center">
                    <span class="flex items-center gap-2 font-medium text-slate-700"><span class="w-3 h-3 rounded-full bg-[#22c55e] border border-slate-700"></span> <span id="lbl-try1">1-аракетте (с 1-й попытки):</span></span>
                    <span id="stat-try1" class="font-bold text-slate-900">0</span>
                </div>
                <div class="flex justify-between items-center">
                    <span class="flex items-center gap-2 font-medium text-slate-700"><span class="w-3 h-3 rounded-full bg-[#eab308] border border-slate-700"></span> <span id="lbl-try2">2-аракетте (со 2-й попытки):</span></span>
                    <span id="stat-try2" class="font-bold text-slate-900">0</span>
                </div>
                <div class="flex justify-between items-center">
                    <span class="flex items-center gap-2 font-medium text-slate-700"><span class="w-3 h-3 rounded-full bg-[#f97316] border border-slate-700"></span> <span id="lbl-try3">3-аракетте (с 3-й попытки):</span></span>
                    <span id="stat-try3" class="font-bold text-slate-900">0</span>
                </div>
                <div class="flex justify-between items-center">
                    <span class="flex items-center gap-2 font-medium text-slate-700"><span class="w-3 h-3 rounded-full bg-[#ef4444] border border-slate-700"></span> <span id="lbl-try4">3+ ката (с подсказкой):</span></span>
                    <span id="stat-try4" class="font-bold text-slate-900">0</span>
                </div>
            </div>

            <div class="flex flex-col sm:flex-row gap-2.5">
                <button id="btn-retry-missed" onclick="practiceMissed()" class="hidden flex-1 py-3 px-4 rounded-xl bg-amber-500 hover:bg-amber-600 text-white font-bold text-sm shadow-sm transition cursor-pointer">
                    🎯 <span id="lbl-retry-missed">Каталарды кайталоо</span> (<span id="missed-count">0</span>)
                </button>
                <button onclick="restartQuiz()" class="flex-1 py-3 px-4 rounded-xl bg-blue-600 hover:bg-blue-700 text-white font-bold text-sm shadow-sm transition cursor-pointer">
                    ↻ <span id="lbl-play-again">Кайра ойноо</span>
                </button>
            </div>
        </div>
    </div>

    <script>
        /**
         * ПОЛНАЯ БАЗА ОБЪЕКТОВ ПО 4 КАРТАМ АТЛАСА БОРСО САЙДИНОВА (116 объектов)
         */
        const ATLAS_DATA = [
            // ================= 1. ИРИ КӨЛДӨР (26 озёр) =================
            { id: 'lake_1', cat: 'lakes', ky: 'Ысык-Көл', ru: 'Озеро Иссык-Куль', x: 796, y: 184 },
            { id: 'lake_2', cat: 'lakes', ky: 'Соң-Көл', ru: 'Озеро Сон-Куль', x: 582, y: 276 },
            { id: 'lake_3', cat: 'lakes', ky: 'Чатыр-Көл', ru: 'Озеро Чатыр-Куль', x: 573, y: 399 },
            { id: 'lake_4', cat: 'lakes', ky: 'Сары-Челек', ru: 'Озеро Сары-Челек', x: 265, y: 280 },
            { id: 'lake_5', cat: 'lakes', ky: 'Беш-Таш', ru: 'Озеро Беш-Таш', x: 298, y: 204 },
            { id: 'lake_6', cat: 'lakes', ky: 'Кара-Токой', ru: 'Озеро Кара-Токой', x: 274, y: 235 },
            { id: 'lake_7', cat: 'lakes', ky: 'Кылаа-Көл', ru: 'Озеро Кылаа-Коль', x: 298, y: 315 },
            { id: 'lake_8', cat: 'lakes', ky: 'Кара-Камыш', ru: 'Озеро Кара-Камыш', x: 306, y: 278 },
            { id: 'lake_9', cat: 'lakes', ky: 'Кара-Суу', ru: 'Озеро Кара-Суу', x: 372, y: 332 },
            { id: 'lake_10', cat: 'lakes', ky: 'Капка-Таш', ru: 'Озеро Капка-Таш', x: 422, y: 310 },
            { id: 'lake_11', cat: 'lakes', ky: 'Кулун-Көлү', ru: 'Озеро Кулун-Колю', x: 458, y: 396 },
            { id: 'lake_12', cat: 'lakes', ky: 'Таш-Булак', ru: 'Озеро Таш-Булак', x: 562, y: 438 },
            { id: 'lake_13', cat: 'lakes', ky: 'Көл-Суу', ru: 'Озеро Кель-Суу', x: 632, y: 432 },
            { id: 'lake_14', cat: 'lakes', ky: 'Көл-Төр', ru: 'Озеро Кель-Тор', x: 585, y: 202 },
            { id: 'lake_15', cat: 'lakes', ky: 'Көл-Үкөк', ru: 'Озеро Кель-Укок', x: 660, y: 216 },
            { id: 'lake_16', cat: 'lakes', ky: 'Көңүр-Өлөң', ru: 'Озеро Конгур-Олен', x: 692, y: 258 },
            { id: 'lake_17', cat: 'lakes', ky: 'Өкүргөн-Көл', ru: 'Озеро Окурген-Коль', x: 702, y: 290 },
            { id: 'lake_18', cat: 'lakes', ky: 'Жашыл-Көл (Күнгөй)', ru: 'Озеро Жашыл-Коль (Кунгей)', x: 735, y: 148 },
            { id: 'lake_19', cat: 'lakes', ky: 'Жашыл-Көл (Тескей)', ru: 'Озеро Жашыл-Коль (Терскей)', x: 768, y: 248 },
            { id: 'lake_20', cat: 'lakes', ky: 'Жуукучак', ru: 'Озеро Джуукучак', x: 810, y: 238 },
            { id: 'lake_21', cat: 'lakes', ky: 'Ала-Көл', ru: 'Озеро Ала-Куль', x: 862, y: 192 },
            { id: 'lake_22', cat: 'lakes', ky: 'Сары-Көл', ru: 'Озеро Сары-Коль', x: 772, y: 318 },
            { id: 'lake_23', cat: 'lakes', ky: 'Патер-Башы', ru: 'Озеро Патер-Башы', x: 806, y: 344 },
            { id: 'lake_24', cat: 'lakes', ky: 'Петров көлү', ru: 'Озеро Петрова', x: 882, y: 266 },
            { id: 'lake_25', cat: 'lakes', ky: 'Мерцбахер', ru: 'Озеро Мерцбахера', x: 985, y: 242 },
            { id: 'lake_26', cat: 'lakes', ky: 'Ай-Көл', ru: 'Озеро Ай-Коль', x: 78, y: 506 },

            // ================= 2. ИРИ МӨҢГҮЛӨР (21 ледник) =================
            { id: 'glac_1', cat: 'glaciers', ky: 'Түндүк Эңилчек', ru: 'Ледник Северный Иныльчек', x: 1018, y: 204 },
            { id: 'glac_2', cat: 'glaciers', ky: 'Түштүк Эңилчек', ru: 'Ледник Южный Иныльчек', x: 1012, y: 242 },
            { id: 'glac_3', cat: 'glaciers', ky: 'Калпаковский', ru: 'Ледник Колпаковского', x: 922, y: 215 },
            { id: 'glac_4', cat: 'glaciers', ky: 'Кашка-Төр', ru: 'Ледник Кашка-Тор', x: 965, y: 212 },
            { id: 'glac_5', cat: 'glaciers', ky: 'Адыр-Төр', ru: 'Ледник Адыр-Тор', x: 968, y: 226 },
            { id: 'glac_6', cat: 'glaciers', ky: 'Кан-Жайлоо', ru: 'Ледник Кан-Джайлоо', x: 956, y: 240 },
            { id: 'glac_7', cat: 'glaciers', ky: 'Кайыңды', ru: 'Ледник Каинды', x: 952, y: 254 },
            { id: 'glac_8', cat: 'glaciers', ky: 'Көйкап', ru: 'Ледник Койкап', x: 954, y: 268 },
            { id: 'glac_9', cat: 'glaciers', ky: 'Петров мөңгүсү', ru: 'Ледник Петрова', x: 892, y: 268 },
            { id: 'glac_10', cat: 'glaciers', ky: 'Жаман-Суу', ru: 'Ледник Джаман-Суу', x: 822, y: 280 },
            { id: 'glac_11', cat: 'glaciers', ky: 'Түндүк Кара-Сай', ru: 'Ледник Северный Кара-Сай', x: 810, y: 294 },
            { id: 'glac_12', cat: 'glaciers', ky: 'Кызыл-Үңөт', ru: 'Ледник Кызыл-Унет', x: 770, y: 344 },
            { id: 'glac_13', cat: 'glaciers', ky: 'Кара-Керме', ru: 'Ледник Кара-Керме', x: 732, y: 376 },
            { id: 'glac_14', cat: 'glaciers', ky: 'Жинди-Суу', ru: 'Ледник Джинди-Суу', x: 510, y: 164 },
            { id: 'glac_15', cat: 'glaciers', ky: 'Гезарт', ru: 'Ледник Гезарт', x: 262, y: 462 },
            { id: 'glac_16', cat: 'glaciers', ky: 'Абрамов', ru: 'Ледник Абрамова', x: 218, y: 484 },
            { id: 'glac_17', cat: 'glaciers', ky: 'Арча-Башы', ru: 'Ледник Арча-Башы', x: 188, y: 506 },
            { id: 'glac_18', cat: 'glaciers', ky: 'Корженевский', ru: 'Ледник Корженевского', x: 338, y: 500 },
            { id: 'glac_19', cat: 'glaciers', ky: 'Ленин', ru: 'Ледник Ленина', x: 324, y: 515 },
            { id: 'glac_20', cat: 'glaciers', ky: 'Каман', ru: 'Ледник Каман', x: 304, y: 526 },
            { id: 'glac_21', cat: 'glaciers', ky: 'Нура', ru: 'Ледник Нура', x: 422, y: 506 },

            // ================= 3. СУУ САКТАГЫЧТАР (20 водохранилищ) =================
            { id: 'res_1', cat: 'reservoirs', ky: 'Токтогул', ru: 'Токтогульское вдхр.', x: 350, y: 270 },
            { id: 'res_2', cat: 'reservoirs', ky: 'Камбар-Ата', ru: 'Камбаратинское вдхр.', x: 394, y: 278 },
            { id: 'res_3', cat: 'reservoirs', ky: 'Күрп-Сай', ru: 'Курпсайское вдхр.', x: 334, y: 298 },
            { id: 'res_4', cat: 'reservoirs', ky: 'Таш-Көмүр', ru: 'Ташкумырское вдхр.', x: 316, y: 312 },
            { id: 'res_5', cat: 'reservoirs', ky: 'Үч-Коргон', ru: 'Учкурганское вдхр.', x: 308, y: 330 },
            { id: 'res_6', cat: 'reservoirs', ky: 'Шамалды-Сай', ru: 'Шамалдысайское вдхр.', x: 302, y: 344 },
            { id: 'res_7', cat: 'reservoirs', ky: 'Киров', ru: 'Кировское вдхр.', x: 230, y: 182 },
            { id: 'res_8', cat: 'reservoirs', ky: 'Касан-Сай', ru: 'Касансайское вдхр.', x: 222, y: 298 },
            { id: 'res_9', cat: 'reservoirs', ky: 'Базар-Коргон', ru: 'Базар-Коргонское вдхр.', x: 305, y: 372 },
            { id: 'res_10', cat: 'reservoirs', ky: 'Көк-Арт', ru: 'Кок-Артское вдхр.', x: 370, y: 376 },
            { id: 'res_11', cat: 'reservoirs', ky: 'Кемпир-Абад', ru: 'Кемпир-Абадское вдхр.', x: 375, y: 412 },
            { id: 'res_12', cat: 'reservoirs', ky: 'Папан', ru: 'Папанское вдхр.', x: 382, y: 452 },
            { id: 'res_13', cat: 'reservoirs', ky: 'Найман', ru: 'Найманское вдхр.', x: 306, y: 472 },
            { id: 'res_14', cat: 'reservoirs', ky: 'Төрт-Күл', ru: 'Торткульское вдхр.', x: 126, y: 495 },
            { id: 'res_15', cat: 'reservoirs', ky: 'Кара-Балта', ru: 'Кара-Балтинское вдхр.', x: 432, y: 148 },
            { id: 'res_16', cat: 'reservoirs', ky: 'Спартак', ru: 'Спартакское вдхр.', x: 456, y: 126 },
            { id: 'res_17', cat: 'reservoirs', ky: 'Сокулук', ru: 'Сокулукское вдхр.', x: 486, y: 162 },
            { id: 'res_18', cat: 'reservoirs', ky: 'Түштүк Ала-Арча', ru: 'Южное Ала-Арчинское вдхр.', x: 518, y: 152 },
            { id: 'res_19', cat: 'reservoirs', ky: 'Орто-Токой', ru: 'Орто-Токойское вдхр.', x: 662, y: 234 },
            { id: 'res_20', cat: 'reservoirs', ky: 'Ат-Башы', ru: 'Ат-Башинское вдхр.', x: 628, y: 344 },

            // ================= 4. ИРИ ДАРЫЯЛАР (49 рек) =================
            { id: 'riv_1', cat: 'rivers', ky: 'Нарын', ru: 'Река Нарын', x: 492, y: 306, path: 'M 682,292 Q 585,302 492,306 Q 422,295 352,272 L 304,340' },
            { id: 'riv_2', cat: 'rivers', ky: 'Чоң-Нарын', ru: 'Река Большой Нарын', x: 745, y: 288, path: 'M 822,276 Q 782,282 745,288 L 682,292' },
            { id: 'riv_3', cat: 'rivers', ky: 'Кичи-Нарын', ru: 'Река Малый Нарын', x: 702, y: 268, path: 'M 742,245 Q 720,258 702,268 L 682,292' },
            { id: 'riv_4', cat: 'rivers', ky: 'Ат-Башы дарыясы', ru: 'Река Ат-Башы', x: 660, y: 344, path: 'M 712,352 Q 682,348 660,344 L 610,312' },
            { id: 'riv_5', cat: 'rivers', ky: 'Алабуга', ru: 'Река Алабуга', x: 542, y: 340, path: 'M 578,362 Q 558,350 542,340 L 520,310' },
            { id: 'riv_6', cat: 'rivers', ky: 'Көкөмерен', ru: 'Река Кёкёмерен', x: 478, y: 248, path: 'M 468,216 Q 475,234 478,248 L 488,300' },
            { id: 'riv_7', cat: 'rivers', ky: 'Суусамыр', ru: 'Река Суусамыр', x: 446, y: 205, path: 'M 410,200 Q 430,202 446,205 L 468,216' },
            { id: 'riv_8', cat: 'rivers', ky: 'Жумгал', ru: 'Река Джумгал', x: 542, y: 238, path: 'M 578,238 Q 558,238 542,238 L 486,245' },
            { id: 'riv_9', cat: 'rivers', ky: 'Чычкан', ru: 'Река Чычкан', x: 360, y: 226, path: 'M 368,200 Q 364,214 360,226 L 354,262' },
            { id: 'riv_10', cat: 'rivers', ky: 'Майлуу-Суу', ru: 'Река Майлуу-Суу', x: 330, y: 345, path: 'M 352,324 Q 340,336 330,345 L 312,368' },
            { id: 'riv_11', cat: 'rivers', ky: 'Көк-Ирим', ru: 'Река Кок-Ирим', x: 468, y: 322, path: 'M 450,344 Q 460,332 468,322 L 482,308' },
            { id: 'riv_12', cat: 'rivers', ky: 'Чүй', ru: 'Река Чу', x: 575, y: 162, path: 'M 650,198 Q 618,174 575,162 Q 520,142 452,120' },
            { id: 'riv_13', cat: 'rivers', ky: 'Чоң-Кемин', ru: 'Река Чон-Кемин', x: 618, y: 145, path: 'M 662,142 Q 640,144 618,145 L 586,160' },
            { id: 'riv_14', cat: 'rivers', ky: 'Кичи-Кемин', ru: 'Река Кичи-Кемин', x: 590, y: 138, path: 'M 615,132 Q 602,135 590,138 L 570,152' },
            { id: 'riv_15', cat: 'rivers', ky: 'Ысык-Ата', ru: 'Река Иссык-Ата', x: 552, y: 158, path: 'M 558,182 Q 555,170 552,158 L 548,140' },
            { id: 'riv_16', cat: 'rivers', ky: 'Аламүдүн', ru: 'Река Аламедин', x: 528, y: 152, path: 'M 532,176 Q 530,162 528,152 L 526,134' },
            { id: 'riv_17', cat: 'rivers', ky: 'Ала-Арча', ru: 'Река Ала-Арча', x: 512, y: 155, path: 'M 515,178 Q 513,166 512,155 L 510,132' },
            { id: 'riv_18', cat: 'rivers', ky: 'Сокулук дарыясы', ru: 'Река Сокулук', x: 486, y: 156, path: 'M 490,178 Q 488,166 486,156 L 484,128' },
            { id: 'riv_19', cat: 'rivers', ky: 'Ак-Суу', ru: 'Река Ак-Суу', x: 462, y: 155, path: 'M 468,180 Q 465,166 462,155 L 458,128' },
            { id: 'riv_20', cat: 'rivers', ky: 'Кара-Балта дарыясы', ru: 'Река Кара-Балта', x: 440, y: 158, path: 'M 446,182 Q 443,168 440,158 L 436,132' },
            { id: 'riv_21', cat: 'rivers', ky: 'Талас', ru: 'Река Талас', x: 264, y: 184, path: 'M 318,195 Q 288,188 264,184 L 198,166' },
            { id: 'riv_22', cat: 'rivers', ky: 'Үрмарал', ru: 'Река Урмарал', x: 282, y: 204, path: 'M 294,218 Q 288,210 282,204 L 274,188' },
            { id: 'riv_23', cat: 'rivers', ky: 'Күмүштак', ru: 'Река Кумуштак', x: 256, y: 202, path: 'M 264,216 Q 260,208 256,202 L 248,184' },
            { id: 'riv_24', cat: 'rivers', ky: 'Кара-Буура', ru: 'Река Кара-Буура', x: 228, y: 198, path: 'M 236,214 Q 232,205 228,198 L 222,182' },
            { id: 'riv_25', cat: 'rivers', ky: 'Күркүрөө-Суу', ru: 'Река Куркуреу-Суу', x: 198, y: 188, path: 'M 206,206 Q 202,196 198,188 L 190,170' },
            { id: 'riv_26', cat: 'rivers', ky: 'Чаткал', ru: 'Река Чаткал', x: 188, y: 258, path: 'M 242,222 Q 212,242 188,258 L 145,284' },
            { id: 'riv_27', cat: 'rivers', ky: 'Касан-Сай дарыясы', ru: 'Река Касан-Сай', x: 228, y: 282, path: 'M 234,254 Q 231,268 228,282 L 220,310' },
            { id: 'riv_28', cat: 'rivers', ky: 'Падыша-Ата', ru: 'Река Падыша-Ата', x: 252, y: 268, path: 'M 256,242 Q 254,255 252,268 L 248,300' },
            { id: 'riv_29', cat: 'rivers', ky: 'Кара-Дарыя', ru: 'Река Карадарья', x: 360, y: 402, path: 'M 415,405 Q 386,404 360,402 L 305,392' },
            { id: 'riv_30', cat: 'rivers', ky: 'Тар', ru: 'Река Тар', x: 456, y: 412, path: 'M 498,416 Q 475,414 456,412 L 415,405' },
            { id: 'riv_31', cat: 'rivers', ky: 'Кара-Кулжа', ru: 'Река Кара-Кульджа', x: 442, y: 394, path: 'M 480,388 Q 460,391 442,394 L 415,405' },
            { id: 'riv_32', cat: 'rivers', ky: 'Яссы (Жазы)', ru: 'Река Яссы (Жазы)', x: 410, y: 380, path: 'M 445,362 Q 425,372 410,380 L 378,402' },
            { id: 'riv_33', cat: 'rivers', ky: 'Куршаб', ru: 'Река Куршаб', x: 400, y: 428, path: 'M 416,455 Q 406,440 400,428 L 382,405' },
            { id: 'riv_34', cat: 'rivers', ky: 'Ак-Буура', ru: 'Река Ак-Буура', x: 382, y: 442, path: 'M 388,468 Q 385,454 382,442 L 368,412' },
            { id: 'riv_35', cat: 'rivers', ky: 'Араван-Сай', ru: 'Река Араван-Сай', x: 346, y: 438, path: 'M 356,465 Q 350,450 346,438 L 330,412' },
            { id: 'riv_36', cat: 'rivers', ky: 'Исфайрам-Сай', ru: 'Река Исфайрам-Сай', x: 295, y: 460, path: 'M 306,488 Q 300,474 295,460 L 278,430' },
            { id: 'riv_37', cat: 'rivers', ky: 'Сох', ru: 'Река Сох', x: 196, y: 472, path: 'M 204,502 Q 200,486 196,472 L 188,436' },
            { id: 'riv_38', cat: 'rivers', ky: 'Исфара', ru: 'Река Исфара', x: 120, y: 476, path: 'M 130,508 Q 125,490 120,476 L 112,445' },
            { id: 'riv_39', cat: 'rivers', ky: 'Кожо-Бакырган', ru: 'Река Ходжа-Бакирган', x: 84, y: 486, path: 'M 98,512 Q 90,498 84,486 L 70,458' },
            { id: 'riv_40', cat: 'rivers', ky: 'Кызыл-Суу (Алай)', ru: 'Река Кызыл-Суу (Алайская)', x: 285, y: 500, path: 'M 368,492 Q 325,496 285,500 L 234,502' },
            { id: 'riv_41', cat: 'rivers', ky: 'Ак-Сай', ru: 'Река Ак-Сай', x: 655, y: 386, path: 'M 615,388 Q 635,387 655,386 L 698,380' },
            { id: 'riv_42', cat: 'rivers', ky: 'Какшаал', ru: 'Река Какшаал', x: 735, y: 374, path: 'M 698,380 Q 718,377 735,374 L 775,364' },
            { id: 'riv_43', cat: 'rivers', ky: 'Үзөңгү-Кууш', ru: 'Река Узенги-Кууш', x: 800, y: 352, path: 'M 770,328 Q 785,340 800,352 L 830,348' },
            { id: 'riv_44', cat: 'rivers', ky: 'Сары-Жаз', ru: 'Река Сары-Джаз', x: 942, y: 256, path: 'M 992,196 Q 966,228 942,256 L 908,302' },
            { id: 'riv_45', cat: 'rivers', ky: 'Эңилчек', ru: 'Река Иныльчек', x: 966, y: 245, path: 'M 1012,238 Q 988,242 966,245 L 942,256' },
            { id: 'riv_46', cat: 'rivers', ky: 'Түп', ru: 'Река Тюп', x: 906, y: 152, path: 'M 945,146 Q 924,148 906,152 L 882,164' },
            { id: 'riv_47', cat: 'rivers', ky: 'Жыргалаң', ru: 'Река Джергалан', x: 902, y: 172, path: 'M 942,168 Q 920,170 902,172 L 878,176' },
            { id: 'riv_48', cat: 'rivers', ky: 'Каракол', ru: 'Река Каракол (Иссык-Куль)', x: 880, y: 186, path: 'M 896,205 Q 886,195 880,186 L 868,180' },
            { id: 'riv_49', cat: 'rivers', ky: 'Барскоон', ru: 'Река Барскоон', x: 808, y: 222, path: 'M 815,244 Q 811,232 808,222 L 804,204' }
        ];

        const CAT_PIN_STYLES = {
            lakes: { fill: '#e0f2fe', stroke: '#0369a1', nameKy: 'Ири көлдөр', nameRu: 'Крупные озёра' },
            glaciers: { fill: '#ecfeff', stroke: '#0f766e', nameKy: 'Ири мөңгүлөр', nameRu: 'Крупные ледники' },
            reservoirs: { fill: '#e0e7ff', stroke: '#3730a3', nameKy: 'Суу сактагычтар', nameRu: 'Водохранилища' },
            rivers: { fill: '#dbeafe', stroke: '#1d4ed8', nameKy: 'Ири дарыялар', nameRu: 'Крупные реки' }
        };

        const SETERRA_RESULTS_COLORS = {
            1: '#22c55e', // 1-я попытка -> зелёный
            2: '#eab308', // 2-я попытка -> жёлтый
            3: '#f97316', // 3-я попытка -> оранжевый
            4: '#ef4444'  // 3+ ошибок -> красный
        };

        const I18N = {
            ky: {
                title: 'Кыргызстан Географиясы — Seterra',
                subtitle: 'Б. Сайдиновдун атласы: Көлдөр • Мөңгүлөр • Суу сактагычтар • Дарыялар',
                langBtn: '🇰🇬 Кыргызча',
                catLabel: 'Карта:',
                cats: {
                    lakes: '💧 Ири көлдөр (26)',
                    glaciers: '❄️ Ири мөңгүлөр (21)',
                    reservoirs: '🏗️ Суу сактагычтар (20)',
                    rivers: '〰️ Ири дарыялар (49)',
                    all: '🌍 Жалпы тест (116)'
                },
                modes: {
                    pin: '📍 Картадан тап (Pin)',
                    choice: '🔘 4 вариант (Quiz)',
                    type: '⌨️ Атын жаз (Type)',
                    learn: '📖 Окуу (Learn)'
                },
                promptPin: 'Басыңыз:',
                promptChoice: 'Бул кайсы объект?',
                promptType: 'Аталышын жазыңыз:',
                promptLearn: 'Окуу режими: картадагы чекитти же дарыяны басыңыз',
                choiceSub: 'Белгиленген объектти тандаңыз:',
                typeSub: 'Белгиленген объекттин аталышын жазыңыз:',
                typePlaceholder: 'Аталышын жазыңыз...',
                skipBtn: 'Өткөрүү →',
                labelsToggle: 'Аталыштар',
                restart: 'Кайра',
                accTitle: 'Тактык',
                timeTitle: 'Убакыт',
                summaryTitle: 'Тест аяктады!',
                summarySub: 'Кыргызстандын физикалык географиясы (Б. Сайдинов атласы)',
                accLabel: 'Тактык',
                timeLabel: 'Убакыт',
                try1: '1-аракетте:',
                try2: '2-аракетте:',
                try3: '3-аракетте:',
                try4: '3+ ката (кызыл):',
                retryMissed: 'Каталарды кайталоо',
                playAgain: 'Кайра ойноо',
                wrongPrefix: 'Бул:',
                neighbors: { kz: 'Казакстан', uz: 'Өзбекстан', tj: 'Тажикстан', cn: 'Кытай' }
            },
            ru: {
                title: 'География Кыргызстана — Seterra',
                subtitle: 'Атлас Б. Сайдинова: Озёра • Ледники • Водохранилища • Реки',
                langBtn: '🇷🇺 Русский',
                catLabel: 'Карта:',
                cats: {
                    lakes: '💧 Крупные озёра (26)',
                    glaciers: '❄️ Крупные ледники (21)',
                    reservoirs: '🏗️ Водохранилища (20)',
                    rivers: '〰️ Крупные реки (49)',
                    all: '🌍 Общий тест (116)'
                },
                modes: {
                    pin: '📍 Найти на карте (Pin)',
                    choice: '🔘 4 варианта (Quiz)',
                    type: '⌨️ Ввести название (Type)',
                    learn: '📖 Обучение (Learn)'
                },
                promptPin: 'Нажмите на:',
                promptChoice: 'Что это за объект?',
                promptType: 'Введите название:',
                promptLearn: 'Режим обучения: нажимайте на объекты на карте',
                choiceSub: 'Выберите отмеченный объект:',
                typeSub: 'Впишите название отмеченного объекта:',
                typePlaceholder: 'Введите название...',
                skipBtn: 'Пропустить →',
                labelsToggle: 'Подписи',
                restart: 'Заново',
                accTitle: 'Точность',
                timeTitle: 'Время',
                summaryTitle: 'Тест завершён!',
                summarySub: 'Физическая география Кыргызстана (Атлас Б. Сайдинова)',
                accLabel: 'Точность',
                timeLabel: 'Время',
                try1: 'С 1-й попытки:',
                try2: 'Со 2-й попытки:',
                try3: 'С 3-й попытки:',
                try4: '3+ ошибки (подсказка):',
                retryMissed: 'Повторить ошибки',
                playAgain: 'Сыграть ещё раз',
                wrongPrefix: 'Это:',
                neighbors: { kz: 'Казахстан', uz: 'Узбекистан', tj: 'Таджикистан', cn: 'Китай' }
            }
        };

        // ================= СОСТОЯНИЕ ПРИЛОЖЕНИЯ =================
        let state = {
            lang: 'ky',
            mode: 'pin',
            category: 'lakes',
            queue: [],
            currentTarget: null,
            attemptsOnCurrent: 0,
            results: {},
            totalQuestions: 0,
            totalClicks: 0,
            correctClicks: 0,
            timerSeconds: 0,
            timerInterval: null,
            soundEnabled: true,
            showAllLabels: false,
            isGameOver: false
        };

        let view = {
            scale: 1,
            x: 0,
            y: 0,
            isDragging: false,
            startX: 0,
            startY: 0,
            hasMoved: false
        };

        // ================= ЗВУКОВЫЕ ЭФФЕКТЫ (Web Audio API) =================
        let audioCtx = null;
        function playSound(type) {
            if (!state.soundEnabled) return;
            try {
                if (!audioCtx) {
                    audioCtx = new (window.AudioContext || window.webkitAudioContext)();
                }
                if (audioCtx.state === 'suspended') audioCtx.resume();

                const osc = audioCtx.createOscillator();
                const gain = audioCtx.createGain();
                osc.connect(gain);
                gain.connect(audioCtx.destination);
                const now = audioCtx.currentTime;

                if (type === 'correct') {
                    osc.type = 'sine';
                    osc.frequency.setValueAtTime(620, now);
                    osc.frequency.setValueAtTime(930, now + 0.065);
                    gain.gain.setValueAtTime(0.11, now);
                    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.26);
                    osc.start(now);
                    osc.stop(now + 0.27);
                } else if (type === 'wrong') {
                    osc.type = 'triangle';
                    osc.frequency.setValueAtTime(165, now);
                    osc.frequency.exponentialRampToValueAtTime(95, now + 0.16);
                    gain.gain.setValueAtTime(0.13, now);
                    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.18);
                    osc.start(now);
                    osc.stop(now + 0.19);
                } else if (type === 'win') {
                    osc.type = 'sine';
                    osc.frequency.setValueAtTime(523.25, now);
                    osc.frequency.setValueAtTime(659.25, now + 0.09);
                    osc.frequency.setValueAtTime(783.99, now + 0.18);
                    osc.frequency.setValueAtTime(1046.5, now + 0.27);
                    gain.gain.setValueAtTime(0.14, now);
                    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.55);
                    osc.start(now);
                    osc.stop(now + 0.56);
                }
            } catch (e) {}
        }

        function toggleSound() {
            state.soundEnabled = !state.soundEnabled;
            document.querySelectorAll('.sound-icon').forEach(el => {
                el.textContent = state.soundEnabled ? '🔊' : '🔇';
            });
        }

        function toggleShowAllLabels() {
            state.showAllLabels = !state.showAllLabels;
            const btn = document.getElementById('btn-show-labels');
            if (state.showAllLabels) {
                btn.classList.remove('bg-slate-800', 'text-slate-200');
                btn.classList.add('bg-amber-500', 'text-slate-950');
            } else {
                btn.classList.remove('bg-amber-500', 'text-slate-950');
                btn.classList.add('bg-slate-800', 'text-slate-200');
            }
            renderMapElements();
        }

        // ================= УТИЛИТЫ =================
        function getLabel(item) {
            return state.lang === 'ky' ? item.ky : item.ru;
        }

        function normalizeStr(str) {
            return str
                .toLowerCase()
                .replace(/ө/g, 'о')
                .replace(/ү/g, 'у')
                .replace(/ң/g, 'н')
                .replace(/ё/g, 'е')
                .replace(/[^a-zа-я0-9]/g, '');
        }

        function shuffleArray(arr) {
            const copy = [...arr];
            for (let i = copy.length - 1; i > 0; i--) {
                const j = Math.floor(Math.random() * (i + 1));
                [copy[i], copy[j]] = [copy[j], copy[i]];
            }
            return copy;
        }

        function getActiveItems() {
            if (state.category === 'all') return ATLAS_DATA;
            return ATLAS_DATA.filter(item => item.cat === state.category);
        }

        // ================= ЛОКАЛИЗАЦИЯ =================
        function toggleLanguage() {
            state.lang = state.lang === 'ky' ? 'ru' : 'ky';
            applyLanguageTexts();
            renderMapElements();
            updatePromptUI();
            if (state.mode === 'choice' && state.currentTarget) {
                renderChoiceButtons();
            } else if (state.mode === 'type' && state.currentTarget) {
                updateTypeSuggestions();
            }
        }

        function applyLanguageTexts() {
            const t = I18N[state.lang];
            document.getElementById('app-title').textContent = t.title;
            document.getElementById('app-subtitle').textContent = t.subtitle;
            document.getElementById('lang-btn-desktop').textContent = t.langBtn;
            document.getElementById('lang-btn-mobile').textContent = state.lang === 'ky' ? 'КЫР' : 'РУС';
            document.getElementById('cat-label').textContent = t.catLabel;

            document.querySelectorAll('.cat-btn').forEach(btn => {
                const cat = btn.dataset.cat;
                if (t.cats[cat]) btn.textContent = t.cats[cat];
            });

            document.getElementById('mode-pin').textContent = t.modes.pin;
            document.getElementById('mode-choice').textContent = t.modes.choice;
            document.getElementById('mode-type').textContent = t.modes.type;
            document.getElementById('mode-learn').textContent = t.modes.learn;

            document.getElementById('choice-subtitle').textContent = t.choiceSub;
            document.getElementById('type-subtitle').textContent = t.typeSub;
            document.getElementById('type-input').placeholder = t.typePlaceholder;
            document.getElementById('btn-skip-type').textContent = t.skipBtn;
            document.getElementById('labels-toggle-text').textContent = t.labelsToggle;
            document.getElementById('restart-label').textContent = t.restart;
            document.getElementById('hud-acc-title').textContent = t.accTitle;
            document.getElementById('hud-time-title').textContent = t.timeTitle;

            document.getElementById('neighbor-kz').textContent = t.neighbors.kz;
            document.getElementById('neighbor-uz').textContent = t.neighbors.uz;
            document.getElementById('neighbor-tj').textContent = t.neighbors.tj;
            document.getElementById('neighbor-cn').textContent = t.neighbors.cn;

            document.getElementById('summary-title').textContent = t.summaryTitle;
            document.getElementById('summary-subtitle').textContent = t.summarySub;
            document.getElementById('summary-acc-label').textContent = t.accLabel;
            document.getElementById('summary-time-label').textContent = t.timeLabel;
            document.getElementById('lbl-try1').textContent = t.try1;
            document.getElementById('lbl-try2').textContent = t.try2;
            document.getElementById('lbl-try3').textContent = t.try3;
            document.getElementById('lbl-try4').textContent = t.try4;
            document.getElementById('lbl-retry-missed').textContent = t.retryMissed;
            document.getElementById('lbl-play-again').textContent = t.playAgain;
        }

        // ================= ОТРИСОВКА КАРТЫ И МАРКЕРОВ =================
        function renderMapElements() {
            const riversLayer = document.getElementById('layer-rivers');
            const pinsLayer = document.getElementById('layer-pins');
            const labelsLayer = document.getElementById('layer-labels');
            const hintArrow = document.getElementById('hint-arrow-layer');

            riversLayer.innerHTML = '';
            pinsLayer.innerHTML = '';
            labelsLayer.innerHTML = '';
            hintArrow.classList.add('hidden');

            const items = getActiveItems();

            items.forEach(item => {
                const resLevel = state.results[item.id];
                const isTarget = state.currentTarget && state.currentTarget.id === item.id;
                const isHinting = isTarget && state.mode === 'pin' && state.attemptsOnCurrent >= 3;
                const isHighlightedTarget = isTarget && (state.mode === 'choice' || state.mode === 'type');

                let fillColor = '#ffffff';
                let strokeColor = '#1e293b';
                let radius = state.category === 'all' ? 4.3 : 5.3;

                if (state.category === 'all' && !resLevel) {
                    fillColor = CAT_PIN_STYLES[item.cat].fill;
                    strokeColor = CAT_PIN_STYLES[item.cat].stroke;
                }

                if (resLevel) {
                    fillColor = SETERRA_RESULTS_COLORS[resLevel];
                    strokeColor = '#0f172a';
                }

                // 1. Интерактивное русло реки
                if (item.path) {
                    const riverGroup = document.createElementNS('http://www.w3.org/2000/svg', 'g');
                    riverGroup.classList.add('geo-pin-group');
                    riverGroup.addEventListener('click', (e) => handleFeatureClick(e, item));

                    const hitPath = document.createElementNS('http://www.w3.org/2000/svg', 'path');
                    hitPath.setAttribute('d', item.path);
                    hitPath.setAttribute('stroke', 'transparent');
                    hitPath.setAttribute('stroke-width', '15');
                    hitPath.setAttribute('fill', 'none');
                    hitPath.setAttribute('stroke-linecap', 'round');

                    const visPath = document.createElementNS('http://www.w3.org/2000/svg', 'path');
                    visPath.setAttribute('d', item.path);
                    visPath.setAttribute('fill', 'none');
                    visPath.setAttribute('stroke-linecap', 'round');
                    visPath.classList.add('river-segment');

                    if (resLevel) {
                        visPath.setAttribute('stroke', SETERRA_RESULTS_COLORS[resLevel]);
                        visPath.setAttribute('stroke-width', '3.8');
                        visPath.setAttribute('opacity', '0.95');
                    } else if (isHinting) {
                        visPath.setAttribute('stroke', '#ef4444');
                        visPath.setAttribute('stroke-width', '5');
                    } else if (isHighlightedTarget) {
                        visPath.setAttribute('stroke', '#06b6d4');
                        visPath.setAttribute('stroke-width', '5');
                    } else {
                        visPath.setAttribute('stroke', '#1d4ed8');
                        visPath.setAttribute('stroke-width', '2.5');
                        visPath.setAttribute('opacity', '0.82');
                    }

                    riverGroup.appendChild(hitPath);
                    riverGroup.appendChild(visPath);
                    riversLayer.appendChild(riverGroup);
                }

                // 2. Кружок-маркер (Pin)
                const pinGroup = document.createElementNS('http://www.w3.org/2000/svg', 'g');
                pinGroup.classList.add('geo-pin-group');
                pinGroup.addEventListener('click', (e) => handleFeatureClick(e, item));

                const hitCircle = document.createElementNS('http://www.w3.org/2000/svg', 'circle');
                hitCircle.setAttribute('cx', item.x);
                hitCircle.setAttribute('cy', item.y);
                hitCircle.setAttribute('r', '11');
                hitCircle.setAttribute('fill', 'transparent');

                const circle = document.createElementNS('http://www.w3.org/2000/svg', 'circle');
                circle.setAttribute('cx', item.x);
                circle.setAttribute('cy', item.y);
                circle.setAttribute('r', radius);
                circle.setAttribute('fill', fillColor);
                circle.setAttribute('stroke', strokeColor);
                circle.setAttribute('stroke-width', '1.8');
                circle.classList.add('pin-circle');

                if (isHinting) {
                    circle.classList.add('hint-pulse-pin');
                    hintArrow.setAttribute('transform', `translate(${item.x}, ${item.y})`);
                    hintArrow.classList.remove('hidden');
                } else if (isHighlightedTarget) {
                    circle.classList.add('target-pulse-pin');
                }

                pinGroup.appendChild(hitCircle);
                pinGroup.appendChild(circle);
                pinsLayer.appendChild(pinGroup);

                // 3. Подписи на карте
                if (resLevel || state.mode === 'learn' || state.showAllLabels) {
                    const text = document.createElementNS('http://www.w3.org/2000/svg', 'text');
                    text.setAttribute('x', item.x);
                    text.setAttribute('y', item.y - 8);
                    text.setAttribute('text-anchor', 'middle');
                    text.setAttribute('font-size', state.category === 'all' ? '8.5' : '9.5');
                    text.setAttribute('font-weight', '700');
                    text.setAttribute('fill', '#0f172a');
                    text.setAttribute('paint-order', 'stroke');
                    text.setAttribute('stroke', '#ffffff');
                    text.setAttribute('stroke-width', '2.8');
                    text.setAttribute('stroke-linejoin', 'round');
                    text.textContent = getLabel(item);
                    labelsLayer.appendChild(text);
                }
            });
        }

        // ================= ОБРАБОТКА КЛИКОВ И РЕЖИМОВ =================
        function handleFeatureClick(event, clickedItem) {
            if (view.hasMoved) return;
            event.stopPropagation();

            // Режим Learn
            if (state.mode === 'learn') {
                playSound('correct');
                showLearnCard(clickedItem);
                showFloatingTooltip(event.clientX, event.clientY, getLabel(clickedItem), 'info');
                return;
            }

            // В режимах Choice и Type клик по уже отгаданному объекту показывает его имя
            if (state.mode === 'choice' || state.mode === 'type') {
                if (state.results[clickedItem.id]) {
                    showFloatingTooltip(event.clientX, event.clientY, getLabel(clickedItem), 'info');
                }
                return;
            }

            // Режим Pin
            if (state.isGameOver || !state.currentTarget) return;

            state.totalClicks++;

            if (clickedItem.id === state.currentTarget.id) {
                playSound('correct');
                state.correctClicks++;
                const scoreLevel = Math.min(state.attemptsOnCurrent + 1, 4);
                state.results[clickedItem.id] = scoreLevel;
                showFloatingTooltip(event.clientX, event.clientY, `✓ ${getLabel(clickedItem)}`, 'correct');
                advanceToNextQuestion();
            } else {
                playSound('wrong');
                state.attemptsOnCurrent++;
                updateHUD();

                const prefix = I18N[state.lang].wrongPrefix;
                showFloatingTooltip(event.clientX, event.clientY, `${prefix} ${getLabel(clickedItem)}`, 'wrong');

                if (state.attemptsOnCurrent === 3) {
                    renderMapElements();
                }
            }
        }

        function showFloatingTooltip(clientX, clientY, text, type) {
            const container = document.getElementById('floating-layer');
            const rect = container.getBoundingClientRect();
            const x = clientX - rect.left;
            const y = clientY - rect.top;

            const badge = document.createElement('div');
            badge.className = 'floating-feedback absolute px-2.5 py-1 rounded-lg text-xs font-extrabold shadow-md whitespace-nowrap z-30';
            badge.style.left = `${Math.max(60, Math.min(rect.width - 60, x))}px`;
            badge.style.top = `${Math.max(25, y - 14)}px`;

            if (type === 'correct') {
                badge.classList.add('bg-emerald-600', 'text-white');
            } else if (type === 'wrong') {
                badge.classList.add('bg-white', 'text-rose-700', 'border', 'border-rose-400');
            } else {
                badge.classList.add('bg-slate-900', 'text-white');
            }

            badge.textContent = text;
            container.appendChild(badge);
            setTimeout(() => badge.remove(), 1150);
        }

        // ================= РЕЖИМ 2: 4 ВАРИАНТА (Quiz) =================
        function renderChoiceButtons() {
            const grid = document.getElementById('choice-buttons-grid');
            grid.innerHTML = '';
            if (!state.currentTarget) return;

            const pool = getActiveItems().filter(i => i.id !== state.currentTarget.id);
            const distractors = shuffleArray(pool).slice(0, 3);
            const options = shuffleArray([state.currentTarget, ...distractors]);

            options.forEach(opt => {
                const btn = document.createElement('button');
                btn.className = 'px-3 py-2 rounded-xl border border-slate-300 bg-slate-50 hover:bg-cyan-50 hover:border-cyan-400 text-xs sm:text-sm font-bold text-slate-800 transition text-center cursor-pointer';
                btn.textContent = getLabel(opt);
                btn.onclick = () => {
                    if (state.isGameOver || !state.currentTarget) return;
                    state.totalClicks++;
                    if (opt.id === state.currentTarget.id) {
                        playSound('correct');
                        state.correctClicks++;
                        state.results[opt.id] = Math.min(state.attemptsOnCurrent + 1, 4);
                        advanceToNextQuestion();
                    } else {
                        playSound('wrong');
                        state.attemptsOnCurrent++;
                        btn.disabled = true;
                        btn.classList.remove('bg-slate-50', 'hover:bg-cyan-50', 'text-slate-800');
                        btn.classList.add('bg-rose-100', 'border-rose-400', 'text-rose-700', 'line-through', 'opacity-75');
                        updateHUD();
                    }
                };
                grid.appendChild(btn);
            });
        }

        // ================= РЕЖИМ 3: ВВОД НАЗВАНИЯ (Type) =================
        const typeInput = document.getElementById('type-input');
        typeInput.addEventListener('input', updateTypeSuggestions);
        typeInput.addEventListener('keydown', (e) => {
            if (e.key === 'Enter') {
                e.preventDefault();
                submitTypeAnswer();
            }
        });

        function insertKyrgyzChar(ch) {
            const start = typeInput.selectionStart || typeInput.value.length;
            const end = typeInput.selectionEnd || typeInput.value.length;
            const val = typeInput.value;
            const charToInsert = start === 0 ? ch : ch.toLowerCase();
            typeInput.value = val.slice(0, start) + charToInsert + val.slice(end);
            typeInput.focus();
            typeInput.setSelectionRange(start + 1, start + 1);
            updateTypeSuggestions();
        }

        function updateTypeSuggestions() {
            const box = document.getElementById('type-suggestions');
            box.innerHTML = '';
            const query = normalizeStr(typeInput.value);
            if (query.length < 1) return;

            const matches = getActiveItems()
                .filter(item => !state.results[item.id] && (
                    normalizeStr(item.ky).includes(query) ||
                    normalizeStr(item.ru).includes(query)
                ))
                .slice(0, 6);

            matches.forEach(item => {
                const chip = document.createElement('button');
                chip.type = 'button';
                chip.className = 'px-2.5 py-1 rounded-lg bg-slate-100 hover:bg-cyan-100 text-xs font-semibold text-slate-700 hover:text-cyan-900 border border-slate-200 transition cursor-pointer';
                chip.textContent = getLabel(item);
                chip.onclick = () => {
                    typeInput.value = getLabel(item);
                    submitTypeAnswer();
                };
                box.appendChild(chip);
            });
        }

        function submitTypeAnswer() {
            if (!state.currentTarget || state.isGameOver) return;
            const userNorm = normalizeStr(typeInput.value);
            if (!userNorm) return;

            const targetKyNorm = normalizeStr(state.currentTarget.ky);
            const targetRuNorm = normalizeStr(state.currentTarget.ru);

            state.totalClicks++;
            if (userNorm === targetKyNorm || userNorm === targetRuNorm) {
                playSound('correct');
                state.correctClicks++;
                state.results[state.currentTarget.id] = Math.min(state.attemptsOnCurrent + 1, 4);
                typeInput.value = '';
                document.getElementById('type-suggestions').innerHTML = '';
                advanceToNextQuestion();
            } else {
                playSound('wrong');
                state.attemptsOnCurrent++;
                typeInput.classList.add('border-rose-500', 'bg-rose-50');
                setTimeout(() => typeInput.classList.remove('border-rose-500', 'bg-rose-50'), 450);
                updateHUD();
            }
        }

        function skipTypeQuestion() {
            if (!state.currentTarget || state.isGameOver) return;
            playSound('wrong');
            state.totalClicks++;
            state.results[state.currentTarget.id] = 4;
            typeInput.value = '';
            document.getElementById('type-suggestions').innerHTML = '';
            advanceToNextQuestion();
        }

        // ================= УПРАВЛЕНИЕ ИГРОВЫМ ЦИКЛОМ =================
        function startQuiz(customItems = null) {
            clearInterval(state.timerInterval);
            document.getElementById('summary-modal').classList.add('hidden');
            closeLearnCard();

            const items = customItems || getActiveItems();
            state.queue = shuffleArray(items);
            state.results = {};
            state.totalQuestions = items.length;
            state.totalClicks = 0;
            state.correctClicks = 0;
            state.attemptsOnCurrent = 0;
            state.timerSeconds = 0;
            state.isGameOver = false;

            document.getElementById('choice-mode-panel').classList.toggle('hidden', state.mode !== 'choice');
            document.getElementById('type-mode-panel').classList.toggle('hidden', state.mode !== 'type');

            if (state.mode === 'learn') {
                state.currentTarget = null;
                updatePromptUI();
                updateHUD();
                renderMapElements();
                return;
            }

            state.currentTarget = state.queue.shift() || null;
            updatePromptUI();
            updateHUD();
            renderMapElements();

            if (state.mode === 'choice') renderChoiceButtons();
            if (state.mode === 'type') {
                typeInput.value = '';
                typeInput.focus();
            }

            state.timerInterval = setInterval(() => {
                state.timerSeconds++;
                updateTimerDisplay();
            }, 1000);
        }

        function advanceToNextQuestion() {
            state.attemptsOnCurrent = 0;
            if (state.queue.length === 0) {
                finishQuiz();
                return;
            }

            state.currentTarget = state.queue.shift();
            updatePromptUI();
            updateHUD();
            renderMapElements();

            if (state.mode === 'choice') renderChoiceButtons();
            if (state.mode === 'type') typeInput.focus();
        }

        function finishQuiz() {
            state.isGameOver = true;
            state.currentTarget = null;
            clearInterval(state.timerInterval);

            updatePromptUI();
            updateHUD();
            renderMapElements();
            playSound('win');

            document.getElementById('choice-mode-panel').classList.add('hidden');
            document.getElementById('type-mode-panel').classList.add('hidden');

            const accuracy = state.totalClicks > 0
                ? Math.round((state.correctClicks / state.totalClicks) * 100)
                : 100;

            let c1 = 0, c2 = 0, c3 = 0, c4 = 0;
            Object.values(state.results).forEach(val => {
                if (val === 1) c1++;
                else if (val === 2) c2++;
                else if (val === 3) c3++;
                else c4++;
            });

            document.getElementById('summary-accuracy').textContent = `${accuracy}%`;
            document.getElementById('summary-time').textContent = formatTime(state.timerSeconds);
            document.getElementById('stat-try1').textContent = c1;
            document.getElementById('stat-try2').textContent = c2;
            document.getElementById('stat-try3').textContent = c3;
            document.getElementById('stat-try4').textContent = c4;

            const missedIds = Object.keys(state.results).filter(id => state.results[id] > 1);
            const retryBtn = document.getElementById('btn-retry-missed');
            if (missedIds.length > 0) {
                retryBtn.classList.remove('hidden');
                document.getElementById('missed-count').textContent = missedIds.length;
            } else {
                retryBtn.classList.add('hidden');
            }

            document.getElementById('summary-modal').classList.remove('hidden');
        }

        function practiceMissed() {
            const missedIds = Object.keys(state.results).filter(id => state.results[id] > 1);
            const missedItems = ATLAS_DATA.filter(item => missedIds.includes(item.id));
            if (missedItems.length > 0) {
                startQuiz(missedItems);
            }
        }

        function restartQuiz() {
            startQuiz();
        }

        // ================= ОБНОВЛЕНИЕ HUD =================
        function updatePromptUI() {
            const t = I18N[state.lang];
            const badge = document.getElementById('prompt-badge');
            const text = document.getElementById('prompt-text');

            if (state.mode === 'learn') {
                badge.textContent = '📖 Learn';
                text.textContent = t.promptLearn;
                return;
            }

            if (state.isGameOver || !state.currentTarget) {
                badge.textContent = '✓';
                text.textContent = t.summaryTitle;
                return;
            }

            if (state.mode === 'pin') {
                badge.textContent = t.promptPin;
                text.textContent = `${getLabel(state.currentTarget)}?`;
            } else if (state.mode === 'choice') {
                badge.textContent = '🔘';
                text.textContent = t.promptChoice;
            } else if (state.mode === 'type') {
                badge.textContent = '⌨️';
                text.textContent = t.promptType;
            }
        }

        function updateHUD() {
            const completed = Object.keys(state.results).length;
            const accuracy = state.totalClicks > 0
                ? Math.round((state.correctClicks / state.totalClicks) * 100)
                : 100;

            const scoreEl = document.getElementById('hud-score');
            scoreEl.textContent = `${accuracy}%`;
            scoreEl.className = 'font-mono-timer font-bold text-xs sm:text-sm mt-0.5 ' +
                (accuracy >= 85 ? 'text-emerald-400' : accuracy >= 60 ? 'text-amber-300' : 'text-rose-400');

            document.getElementById('hud-progress').textContent = `${completed} / ${state.totalQuestions}`;
            updateTimerDisplay();
        }

        function formatTime(sec) {
            const m = String(Math.floor(sec / 60)).padStart(2, '0');
            const s = String(sec % 60).padStart(2, '0');
            return `${m}:${s}`;
        }

        function updateTimerDisplay() {
            document.getElementById('hud-timer').textContent = formatTime(state.timerSeconds);
        }

        function setCategory(cat) {
            state.category = cat;
            document.querySelectorAll('.cat-btn').forEach(btn => {
                const active = btn.dataset.cat === cat;
                btn.className = active
                    ? 'cat-btn whitespace-nowrap px-3 py-1 rounded-full text-xs font-bold transition bg-blue-600 text-white shadow-sm cursor-pointer'
                    : 'cat-btn whitespace-nowrap px-3 py-1 rounded-full text-xs font-semibold transition bg-white text-slate-700 border border-slate-200 hover:bg-slate-100 cursor-pointer';
            });
            resetZoom();
            startQuiz();
        }

        function setGameMode(mode) {
            state.mode = mode;
            document.querySelectorAll('.mode-btn').forEach(btn => {
                const isThis = btn.id === `mode-${mode}`;
                btn.className = isThis
                    ? 'mode-btn whitespace-nowrap px-2.5 py-1 rounded-lg text-xs font-bold transition bg-white text-blue-700 shadow-sm cursor-pointer'
                    : 'mode-btn whitespace-nowrap px-2.5 py-1 rounded-lg text-xs font-semibold transition text-slate-600 hover:text-slate-900 cursor-pointer';
            });
            startQuiz();
        }

        function showLearnCard(item) {
            const card = document.getElementById('learn-info-card');
            const catMeta = CAT_PIN_STYLES[item.cat];
            document.getElementById('learn-cat-badge').textContent = state.lang === 'ky' ? catMeta.nameKy : catMeta.nameRu;
            document.getElementById('learn-title').textContent = state.lang === 'ky' ? item.ky : item.ru;
            document.getElementById('learn-alt-name').textContent = state.lang === 'ky' ? item.ru : item.ky;
            card.classList.remove('hidden');
        }

        function closeLearnCard() {
            document.getElementById('learn-info-card').classList.add('hidden');
        }

        function toggleLegend() {
            document.getElementById('legend-popover').classList.toggle('hidden');
        }

        // ================= МАСШТАБИРОВАНИЕ И ПЕРЕТАСКИВАНИЕ КАРТЫ =================
        const svgEl = document.getElementById('kyrgyzstan-svg');
        const viewportGroup = document.getElementById('viewport-group');

        function applyViewportTransform() {
            viewportGroup.setAttribute('transform', `translate(${view.x}, ${view.y}) scale(${view.scale})`);
        }

        function zoomMap(factor) {
            const newScale = Math.max(0.85, Math.min(5.5, view.scale * factor));
            const cx = 550;
            const cy = 290;
            view.x = cx - (cx - view.x) * (newScale / view.scale);
            view.y = cy - (cy - view.y) * (newScale / view.scale);
            view.scale = newScale;
            applyViewportTransform();
        }

        function resetZoom() {
            view.scale = 1;
            view.x = 0;
            view.y = 0;
            applyViewportTransform();
        }

        svgEl.addEventListener('wheel', (e) => {
            e.preventDefault();
            const factor = e.deltaY < 0 ? 1.18 : 0.85;
            zoomMap(factor);
        }, { passive: false });

        svgEl.addEventListener('pointerdown', (e) => {
            view.isDragging = true;
            view.hasMoved = false;
            view.startX = e.clientX;
            view.startY = e.clientY;
        });

        window.addEventListener('pointermove', (e) => {
            if (!view.isDragging) return;
            const dx = e.clientX - view.startX;
            const dy = e.clientY - view.startY;
            if (Math.abs(dx) > 4 || Math.abs(dy) > 4) {
                view.hasMoved = true;
            }
            if (view.hasMoved) {
                const rect = svgEl.getBoundingClientRect();
                const scaleRatioX = 1100 / rect.width;
                const scaleRatioY = 580 / rect.height;
                view.x += dx * scaleRatioX;
                view.y += dy * scaleRatioY;
                view.startX = e.clientX;
                view.startY = e.clientY;
                applyViewportTransform();
            }
        });

        window.addEventListener('pointerup', () => {
            view.isDragging = false;
            setTimeout(() => { view.hasMoved = false; }, 30);
        });

        // Старт при загрузке
        if (document.readyState === 'loading') {
            document.addEventListener('DOMContentLoaded', () => {
                applyLanguageTexts();
                startQuiz();
            });
        } else {
            applyLanguageTexts();
            startQuiz();
        }
    </script>
</body>
</html>
