<!DOCTYPE html>
<html lang="pl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Pogoda</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@200;300;400;500;600;700&display=swap" rel="stylesheet">
    <style>
        :root {
            --card-bg: rgba(255, 255, 255, 0.16);
            --card-border: rgba(255, 255, 255, 0.2);
            --card-shadow: 0 8px 32px rgba(0, 0, 0, 0.1);
        }

        body {
            font-family: 'Inter', system-ui, -apple-system, sans-serif;
            min-height: 100vh;
            color: #ffffff;
            -webkit-tap-highlight-color: transparent;
            overflow-x: hidden;
            transition: background 1s ease;
            background: linear-gradient(180deg, #2d72e3 0%, #5b9af5 45%, #93c5fd 100%);
        }

        /* Dynamiczne motywy nieba Samsung Weather (One UI) */
        body.theme-clear-day {
            background: linear-gradient(180deg, #2d72e3 0%, #5b9af5 45%, #93c5fd 100%);
        }
        body.theme-cloudy-day {
            background: linear-gradient(180deg, #4b5c74 0%, #687c96 50%, #8fa3bd 100%);
        }
        body.theme-rain-day {
            background: linear-gradient(180deg, #334155 0%, #475569 50%, #64748b 100%);
        }
        body.theme-night {
            background: linear-gradient(180deg, #0b132b 0%, #1c2541 50%, #2a3958 100%);
        }

        /* Subtelne efekty atmosferyczne */
        .sky-fx {
            position: fixed;
            inset: 0;
            pointer-events: none;
            z-index: 0;
            overflow: hidden;
        }
        .sun-glow {
            position: absolute;
            top: -80px;
            right: -60px;
            width: 320px;
            height: 320px;
            border-radius: 50%;
            background: radial-gradient(circle, rgba(255, 243, 196, 0.45) 0%, rgba(255, 255, 255, 0) 70%);
            transition: opacity 0.8s ease;
        }
        .cloud-blob {
            position: absolute;
            border-radius: 999px;
            background: rgba(255, 255, 255, 0.14);
            filter: blur(28px);
            animation: drift 24s ease-in-out infinite alternate;
        }
        .cloud-1 { width: 260px; height: 90px; top: 8%; left: -40px; }
        .cloud-2 { width: 320px; height: 110px; top: 22%; right: -60px; animation-delay: -9s; }
        @keyframes drift {
            from { transform: translateX(0px); }
            to { transform: translateX(40px); }
        }

        .rain-layer {
            position: absolute;
            inset: 0;
            opacity: 0;
            transition: opacity 0.8s ease;
            background-image: linear-gradient(
                170deg,
                rgba(255, 255, 255, 0) 0%,
                rgba(255, 255, 255, 0) 46%,
                rgba(255, 255, 255, 0.25) 50%,
                rgba(255, 255, 255, 0) 54%,
                rgba(255, 255, 255, 0) 100%
            );
            background-size: 90px 160px;
            animation: rainFall 0.9s linear infinite;
        }
        @keyframes rainFall {
            from { background-position: 0 0; }
            to { background-position: -30px 160px; }
        }

        body.theme-clear-day .sun-glow { opacity: 1; }
        body.theme-cloudy-day .sun-glow,
        body.theme-rain-day .sun-glow,
        body.theme-night .sun-glow { opacity: 0.15; }
        body.theme-rain-day .rain-layer { opacity: 0.6; }

        /* Karty One UI */
        .oneui-card {
            background: var(--card-bg);
            backdrop-filter: blur(22px);
            -webkit-backdrop-filter: blur(22px);
            border: 1px solid var(--card-border);
            border-radius: 24px;
            box-shadow: var(--card-shadow);
        }

        .oneui-btn {
            background: rgba(255, 255, 255, 0.16);
            backdrop-filter: blur(12px);
            -webkit-backdrop-filter: blur(12px);
            border-radius: 9999px;
            transition: background 0.2s ease, transform 0.15s ease;
        }
        .oneui-btn:active {
            transform: scale(0.92);
            background: rgba(255, 255, 255, 0.28);
        }

        .no-scrollbar::-webkit-scrollbar { display: none; }
        .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }

        @keyframes fadeUp {
            from { opacity: 0; transform: translateY(12px); }
            to { opacity: 1; transform: translateY(0); }
        }
        .animate-fade-up {
            animation: fadeUp 0.4s cubic-bezier(0.22, 1, 0.36, 1) forwards;
        }

        .temp-bar-track {
            background: rgba(255, 255, 255, 0.22);
        }
        .temp-bar-fill {
            background: linear-gradient(90deg, #7dd3fc 0%, #fde047 60%, #fb923c 100%);
        }
        .uv-scale-track {
            background: linear-gradient(90deg, #4ade80 0%, #facc15 35%, #fb923c 65%, #f43f5e 100%);
        }
    </style>
</head>
<body class="theme-clear-day antialiased selection:bg-white/30 selection:text-white pb-10">

    <!-- Efekty atmosferyczne -->
    <div class="sky-fx" aria-hidden="true">
        <div class="sun-glow"></div>
        <div class="cloud-blob cloud-1"></div>
        <div class="cloud-blob cloud-2"></div>
        <div class="rain-layer"></div>
    </div>

    <!-- Główny kontener mobile-first -->
    <div class="relative z-10 max-w-md mx-auto px-4 pt-3 sm:pt-5 space-y-4">

        <!-- Górny pasek nawigacji One UI -->
        <header class="flex items-center justify-between py-1">
            <button id="openSearchBtn" type="button" aria-label="Szukaj miasta"
                class="oneui-btn p-2.5 text-white flex items-center justify-center">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h10"/>
                </svg>
            </button>

            <div class="flex items-center gap-2">
                <button id="refreshBtn" type="button" aria-label="Odśwież pogodę"
                    class="oneui-btn p-2.5 text-white flex items-center justify-center">
                    <svg id="refreshIcon" class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15"/>
                    </svg>
                </button>
                <button id="gpsBtn" type="button" aria-label="Moja lokalizacja GPS"
                    class="oneui-btn p-2.5 text-white flex items-center justify-center">
                    <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M12 2v3m0 14v3m10-10h-3M5 12H2m15.07-5.07l-2.12 2.12M9.05 14.95l-2.12 2.12m0-10.14l2.12 2.12m5.9 5.9l2.12 2.12"/>
                        <circle cx="12" cy="12" r="3"/>
                    </svg>
                </button>
            </div>
        </header>

        <!-- Wysuwany panel wyszukiwania miast -->
        <div id="searchOverlay" class="hidden fixed inset-0 z-50 bg-slate-950/60 backdrop-blur-md flex items-start justify-center p-4 pt-12">
            <div class="w-full max-w-md bg-slate-900/95 border border-white/15 rounded-3xl p-4 shadow-2xl space-y-3">
                <div class="flex items-center gap-2">
                    <div class="relative flex-1">
                        <div class="absolute inset-y-0 left-0 pl-3.5 flex items-center pointer-events-none">
                            <svg class="w-4 h-4 text-white/60" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z"/>
                            </svg>
                        </div>
                        <input id="searchInput" type="text" placeholder="Wpisz nazwę miasta..." autocomplete="off"
                            class="w-full bg-white/10 border border-white/15 rounded-2xl py-3 pl-10 pr-4 text-sm text-white placeholder-white/50 focus:outline-none focus:ring-2 focus:ring-sky-400">
                    </div>
                    <button id="closeSearchBtn" type="button" class="px-3 py-2 text-sm font-medium text-white/80 hover:text-white">
                        Zamknij
                    </button>
                </div>
                <div id="searchResults" class="max-h-72 overflow-y-auto divide-y divide-white/10 rounded-2xl"></div>
            </div>
        </div>

        <!-- Pasek powiadomień / błędów -->
        <div id="statusToast" class="hidden oneui-card px-4 py-3 text-xs font-medium text-center text-white"></div>

        <!-- Stan ładowania -->
        <div id="loadingState" class="py-24 flex flex-col items-center justify-center space-y-4">
            <div class="w-9 h-9 border-[3px] border-white/25 border-t-white rounded-full animate-spin"></div>
            <p class="text-sm text-white/90 font-medium">Pobieranie pogody...</p>
        </div>

        <!-- Główna zawartość aplikacji -->
        <main id="weatherContent" class="hidden space-y-4 animate-fade-up">

            <!-- Sekcja główna (Hero) -->
            <section class="pt-4 pb-6 px-2 text-center flex flex-col items-center">
                <div class="flex items-center justify-center gap-3">
                    <span id="currentTemp" class="text-[84px] leading-none font-extralight tracking-tighter text-white drop-shadow-sm">--°</span>
                    <div id="mainWeatherIcon" class="w-16 h-16 flex items-center justify-center"></div>
                </div>

                <div class="flex items-center justify-center gap-1.5 mt-3">
                    <svg class="w-4 h-4 text-white/90" fill="currentColor" viewBox="0 0 20 20">
                        <path fill-rule="evenodd" d="M5.05 4.05a7 7 0 119.9 9.9L10 18.9l-4.95-4.95a7 7 0 010-9.9zM10 11a2 2 0 100-4 2 2 0 000 4z" clip-rule="evenodd"/>
                    </svg>
                    <h1 id="cityName" class="text-2xl font-medium tracking-tight text-white">--</h1>
                </div>

                <p id="weatherDesc" class="text-base font-normal text-white/90 mt-1">--</p>

                <p class="text-sm font-normal text-white/85 mt-2">
                    <span id="todayMax">--°</span> / <span id="todayMin">--°</span>
                    <span class="mx-1.5 opacity-60">•</span>
                    Odczuwalna <span id="feelsLike" class="font-medium text-white">--°</span>
                </p>
                <p id="currentDate" class="text-xs text-white/75 mt-1 capitalize">--</p>
            </section>

            <!-- Karta 1: Prognoza godzinowa (24h) + wykres SVG (bez zewnętrznych bibliotek) -->
            <section class="oneui-card p-4 space-y-4">
                <div class="flex items-center justify-between px-1">
                    <h2 class="text-xs font-semibold uppercase tracking-wider text-white/80">Prognoza godzinowa (24h)</h2>
                    <div class="flex items-center gap-3 text-[11px] text-white/80">
                        <span class="flex items-center gap-1"><span class="w-2 h-2 rounded-full bg-white"></span>Temp.</span>
                        <span class="flex items-center gap-1"><span class="w-2 h-2 rounded-full bg-sky-200"></span>Opady</span>
                    </div>
                </div>

                <!-- Przewijany pasek godzinowy -->
                <div id="hourlyStrip" class="flex gap-3 overflow-x-auto no-scrollbar pb-1 px-1"></div>

                <!-- Własny, lekki wykres SVG -->
                <div class="w-full pt-1">
                    <div id="hourlyChartContainer" class="w-full h-36"></div>
                </div>
            </section>

            <!-- Karta 2: Prognoza na 15 dni (domyślnie 7 dni z przyciskiem rozwijania) -->
            <section class="oneui-card p-4">
                <div class="flex items-center justify-between px-1 mb-2">
                    <h2 id="dailyTitle" class="text-xs font-semibold uppercase tracking-wider text-white/80">Prognoza na 15 dni</h2>
                    <span id="dailyCountBadge" class="text-[11px] font-medium text-white/75">7 z 15 dni</span>
                </div>
                <div id="dailyForecast" class="divide-y divide-white/10"></div>
                <button id="toggleDailyBtn" type="button"
                    class="mt-3 w-full py-2.5 rounded-2xl bg-white/15 hover:bg-white/25 active:scale-[0.99] transition text-xs font-semibold text-white flex items-center justify-center gap-1.5">
                    <span id="toggleDailyText">Pokaż wszystkie 15 dni</span>
                    <svg id="toggleDailyIcon" class="w-4 h-4 transition-transform duration-300" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/>
                    </svg>
                </button>
            </section>

            <!-- Karta 3: Siatka 6 szczegółowych kafelków -->
            <section class="grid grid-cols-2 gap-3">
                <!-- Indeks UV -->
                <div class="oneui-card p-4 flex flex-col justify-between min-h-[126px]">
                    <div class="flex items-center gap-1.5 text-white/80 text-xs font-medium">
                        <svg class="w-4 h-4 text-amber-300" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                            <circle cx="12" cy="12" r="4"/>
                            <path stroke-linecap="round" d="M12 2v2m0 16v2M4.93 4.93l1.41 1.41m11.32 11.32l1.41 1.41M2 12h2m16 0h2M4.93 19.07l1.41-1.41m11.32-11.32l1.41-1.41"/>
                        </svg>
                        <span>Indeks UV</span>
                    </div>
                    <div class="my-1">
                        <div class="flex items-baseline gap-2">
                            <span id="uvVal" class="text-2xl font-medium text-white">--</span>
                            <span id="uvLabel" class="text-xs font-medium text-white/90">Niski</span>
                        </div>
                    </div>
                    <div class="w-full h-1.5 rounded-full uv-scale-track relative overflow-hidden">
                        <div id="uvMarker" class="absolute top-1/2 -translate-y-1/2 w-2.5 h-2.5 rounded-full bg-white shadow border border-black/20 transition-all duration-500" style="left: 5%;"></div>
                    </div>
                </div>

                <!-- Wilgotność -->
                <div class="oneui-card p-4 flex flex-col justify-between min-h-[126px]">
                    <div class="flex items-center gap-1.5 text-white/80 text-xs font-medium">
                        <svg class="w-4 h-4 text-sky-200" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M12 3s-6 6.5-6 11a6 6 0 0012 0c0-4.5-6-11-6-11z"/>
                        </svg>
                        <span>Wilgotność</span>
                    </div>
                    <div class="flex items-baseline gap-1">
                        <span id="humidityVal" class="text-2xl font-medium text-white">--</span>
                        <span class="text-sm text-white/80">%</span>
                    </div>
                    <p id="humidityDesc" class="text-xs text-white/75">--</p>
                </div>

                <!-- Wiatr -->
                <div class="oneui-card p-4 flex flex-col justify-between min-h-[126px]">
                    <div class="flex items-center gap-1.5 text-white/80 text-xs font-medium">
                        <svg class="w-4 h-4 text-teal-200" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M9.59 4.59A2 2 0 1111 8H2m10.59 11.41A2 2 0 1014 16H2m15.73-8.27A2.5 2.5 0 1119.5 12H2"/>
                        </svg>
                        <span>Wiatr</span>
                    </div>
                    <div class="flex items-baseline gap-1">
                        <span id="windSpeed" class="text-2xl font-medium text-white">--</span>
                        <span class="text-xs text-white/80">km/h</span>
                    </div>
                    <p id="windDir" class="text-xs text-white/75">Kierunek: --</p>
                </div>

                <!-- Ciśnienie -->
                <div class="oneui-card p-4 flex flex-col justify-between min-h-[126px]">
                    <div class="flex items-center gap-1.5 text-white/80 text-xs font-medium">
                        <svg class="w-4 h-4 text-indigo-200" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M12 8v4l3 2m6-2a9 9 0 11-18 0 9 9 0 0118 0z"/>
                        </svg>
                        <span>Ciśnienie</span>
                    </div>
                    <div class="flex items-baseline gap-1">
                        <span id="pressureVal" class="text-2xl font-medium text-white">--</span>
                        <span class="text-xs text-white/80">hPa</span>
                    </div>
                    <p id="pressureDesc" class="text-xs text-white/75">W normie</p>
                </div>

                <!-- Opady -->
                <div class="oneui-card p-4 flex flex-col justify-between min-h-[126px]">
                    <div class="flex items-center gap-1.5 text-white/80 text-xs font-medium">
                        <svg class="w-4 h-4 text-sky-300" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M19 16.9A5 5 0 0018 7h-1.26a8 8 0 10-11.62 9"/>
                            <path stroke-linecap="round" stroke-linejoin="round" d="M8 19l-1 2m6-2l-1 2m6-2l-1 2"/>
                        </svg>
                        <span>Opady</span>
                    </div>
                    <div class="flex items-baseline gap-1">
                        <span id="precipVal" class="text-2xl font-medium text-white">--</span>
                        <span class="text-xs text-white/80">mm</span>
                    </div>
                    <p id="precipProb" class="text-xs text-white/75">Szansa: --%</p>
                </div>

                <!-- Odczuwalna -->
                <div class="oneui-card p-4 flex flex-col justify-between min-h-[126px]">
                    <div class="flex items-center gap-1.5 text-white/80 text-xs font-medium">
                        <svg class="w-4 h-4 text-rose-200" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M14 14.76V3.5a2.5 2.5 0 00-5 0v11.26a4.5 4.5 0 105 0z"/>
                        </svg>
                        <span>Odczuwalna</span>
                    </div>
                    <div class="flex items-baseline gap-1">
                        <span id="feelsLikeTile" class="text-2xl font-medium text-white">--°</span>
                        <span class="text-xs text-white/80">C</span>
                    </div>
                    <p id="feelsLikeDesc" class="text-xs text-white/75">Temperatura</p>
                </div>
            </section>

            <footer class="text-center text-[11px] text-white/65 pt-2">
                Dane pogodowe: Open-Meteo API
            </footer>
        </main>
    </div>

    <script>
        // Domyślne miasto (Ostrołęka) – ładowane od razu bez czekania na GPS
        const DEFAULT_CITY = {
            name: 'Ostrołęka',
            latitude: 53.0861,
            longitude: 21.5750
        };

        let searchTimeout = null;
        let currentCityState = null;
        let latestDailyData = null;
        let showAll15Days = false;
        let toastTimer = null;

        // Elementy DOM
        const openSearchBtn = document.getElementById('openSearchBtn');
        const closeSearchBtn = document.getElementById('closeSearchBtn');
        const searchOverlay = document.getElementById('searchOverlay');
        const searchInput = document.getElementById('searchInput');
        const searchResults = document.getElementById('searchResults');
        const refreshBtn = document.getElementById('refreshBtn');
        const refreshIcon = document.getElementById('refreshIcon');
        const gpsBtn = document.getElementById('gpsBtn');
        const statusToast = document.getElementById('statusToast');
        const loadingState = document.getElementById('loadingState');
        const weatherContent = document.getElementById('weatherContent');
        const toggleDailyBtn = document.getElementById('toggleDailyBtn');
        const toggleDailyText = document.getElementById('toggleDailyText');
        const toggleDailyIcon = document.getElementById('toggleDailyIcon');
        const dailyCountBadge = document.getElementById('dailyCountBadge');
        const dailyTitle = document.getElementById('dailyTitle');

        // Pomocnicza funkcja fetch z 10-sekundowym timeoutem (AbortController)
        async function fetchWithTimeout(url, timeoutMs = 10000) {
            const controller = new AbortController();
            const timerId = setTimeout(() => controller.abort(), timeoutMs);
            try {
                const response = await fetch(url, { signal: controller.signal });
                return response;
            } finally {
                clearTimeout(timerId);
            }
        }

        // Dynamiczne tło nieba
        function applyWeatherTheme(code, isDay) {
            const body = document.body;
            body.classList.remove('theme-clear-day', 'theme-cloudy-day', 'theme-rain-day', 'theme-night');
            if (!isDay) {
                body.classList.add('theme-night');
                return;
            }
            if (code === 0 || code === 1) {
                body.classList.add('theme-clear-day');
            } else if (code === 2 || code === 3 || code === 45 || code === 48) {
                body.classList.add('theme-cloudy-day');
            } else {
                body.classList.add('theme-rain-day');
            }
        }

        // Mapowanie kodów WMO
        function getWeatherInfo(code, isDay = 1) {
            const map = {
                0: { desc: 'Bezchmurnie', icon: isDay ? 'sun' : 'moon' },
                1: { desc: 'Przeważnie bezchmurnie', icon: isDay ? 'sun-cloud' : 'moon-cloud' },
                2: { desc: 'Częściowe zachmurzenie', icon: isDay ? 'sun-cloud' : 'moon-cloud' },
                3: { desc: 'Pochmurno', icon: 'cloud' },
                45: { desc: 'Mgła', icon: 'fog' },
                48: { desc: 'Mgła osadzająca szadź', icon: 'fog' },
                51: { desc: 'Lekka mżawka', icon: 'rain' },
                53: { desc: 'Umiarkowana mżawka', icon: 'rain' },
                55: { desc: 'Gęsta mżawka', icon: 'rain' },
                56: { desc: 'Marznąca mżawka', icon: 'snow-rain' },
                57: { desc: 'Silna marznąca mżawka', icon: 'snow-rain' },
                61: { desc: 'Lekki deszcz', icon: 'rain' },
                63: { desc: 'Umiarkowany deszcz', icon: 'rain' },
                65: { desc: 'Silny deszcz', icon: 'heavy-rain' },
                66: { desc: 'Marznący deszcz', icon: 'snow-rain' },
                67: { desc: 'Silny marznący deszcz', icon: 'snow-rain' },
                71: { desc: 'Lekki śnieg', icon: 'snow' },
                73: { desc: 'Umiarkowany śnieg', icon: 'snow' },
                75: { desc: 'Silny śnieg', icon: 'snow' },
                77: { desc: 'Ziarna śnieżne', icon: 'snow' },
                80: { desc: 'Przelotny deszcz', icon: 'rain' },
                81: { desc: 'Umiarkowany przelotny deszcz', icon: 'heavy-rain' },
                82: { desc: 'Ulewny deszcz', icon: 'heavy-rain' },
                85: { desc: 'Przelotny śnieg', icon: 'snow' },
                86: { desc: 'Silny przelotny śnieg', icon: 'snow' },
                95: { desc: 'Burza', icon: 'storm' },
                96: { desc: 'Burza z lekkim gradem', icon: 'storm' },
                99: { desc: 'Burza z silnym gradem', icon: 'storm' }
            };
            return map[code] || { desc: 'Zmienna pogoda', icon: 'cloud' };
        }

        // Minimalistyczne ikony SVG One UI
        function getWeatherIconSvg(type, sizeClass = 'w-7 h-7') {
            switch (type) {
                case 'sun':
                    return `<svg class="${sizeClass}" viewBox="0 0 24 24" fill="none">
                        <circle cx="12" cy="12" r="5.5" fill="#fde047"/>
                        <path stroke="#fef08a" stroke-width="2" stroke-linecap="round" d="M12 2.5v2m0 15v2M5.28 5.28l1.41 1.41m10.62 10.62l1.41 1.41M2.5 12h2m15 0h2M5.28 18.72l1.41-1.41m10.62-10.62l1.41-1.41"/>
                    </svg>`;
                case 'moon':
                    return `<svg class="${sizeClass}" viewBox="0 0 24 24" fill="none">
                        <path d="M20.5 13.5A8.5 8.5 0 1110.5 3.5a6.5 6.5 0 0010 10z" fill="#fef08a"/>
                    </svg>`;
                case 'sun-cloud':
                    return `<svg class="${sizeClass}" viewBox="0 0 24 24" fill="none">
                        <circle cx="15" cy="8.5" r="4" fill="#fde047"/>
                        <path d="M6.5 18h10a3.8 3.8 0 000-7.6h-.5a5.2 5.2 0 00-10.1 1.2A3.2 3.2 0 006.5 18z" fill="#ffffff"/>
                    </svg>`;
                case 'moon-cloud':
                    return `<svg class="${sizeClass}" viewBox="0 0 24 24" fill="none">
                        <path d="M18.5 9.5A4 4 0 0113.5 4.5a4 4 0 005 5z" fill="#fde68a"/>
                        <path d="M6.5 18h10a3.8 3.8 0 000-7.6h-.5a5.2 5.2 0 00-10.1 1.2A3.2 3.2 0 006.5 18z" fill="#e2e8f0"/>
                    </svg>`;
                case 'cloud':
                    return `<svg class="${sizeClass}" viewBox="0 0 24 24" fill="none">
                        <path d="M6.5 18h10.5a4 4 0 000-8h-.6a5.4 5.4 0 00-10.5 1.2A3.4 3.4 0 006.5 18z" fill="#f1f5f9"/>
                    </svg>`;
                case 'fog':
                    return `<svg class="${sizeClass}" viewBox="0 0 24 24" fill="none" stroke="#f1f5f9" stroke-width="2" stroke-linecap="round">
                        <path d="M4 10h16M6 14h12M4 18h16"/>
                    </svg>`;
                case 'rain':
                    return `<svg class="${sizeClass}" viewBox="0 0 24 24" fill="none">
                        <path d="M6.5 15h10.5a3.8 3.8 0 000-7.6h-.5a5.2 5.2 0 00-10.1 1.2A3.2 3.2 0 006.5 15z" fill="#f1f5f9"/>
                        <path d="M9 18l-1 3M13 18l-1 3M17 18l-1 3" stroke="#bae6fd" stroke-width="2" stroke-linecap="round"/>
                    </svg>`;
                case 'heavy-rain':
                    return `<svg class="${sizeClass}" viewBox="0 0 24 24" fill="none">
                        <path d="M6.5 14h10.5a3.8 3.8 0 000-7.6h-.5a5.2 5.2 0 00-10.1 1.2A3.2 3.2 0 006.5 14z" fill="#e2e8f0"/>
                        <path d="M8 17l-1.5 4M12 17l-1.5 4M16 17l-1.5 4" stroke="#7dd3fc" stroke-width="2.2" stroke-linecap="round"/>
                    </svg>`;
                case 'snow':
                    return `<svg class="${sizeClass}" viewBox="0 0 24 24" fill="none">
                        <path d="M6.5 15h10.5a3.8 3.8 0 000-7.6h-.5a5.2 5.2 0 00-10.1 1.2A3.2 3.2 0 006.5 15z" fill="#f8fafc"/>
                        <circle cx="9" cy="19" r="1.3" fill="#ffffff"/>
                        <circle cx="13" cy="20.5" r="1.3" fill="#ffffff"/>
                        <circle cx="16.5" cy="18.5" r="1.3" fill="#ffffff"/>
                    </svg>`;
                case 'snow-rain':
                    return `<svg class="${sizeClass}" viewBox="0 0 24 24" fill="none">
                        <path d="M6.5 15h10.5a3.8 3.8 0 000-7.6h-.5a5.2 5.2 0 00-10.1 1.2A3.2 3.2 0 006.5 15z" fill="#f1f5f9"/>
                        <path d="M9 18l-1 3" stroke="#bae6fd" stroke-width="2" stroke-linecap="round"/>
                        <circle cx="14.5" cy="19.5" r="1.4" fill="#ffffff"/>
                    </svg>`;
                case 'storm':
                    return `<svg class="${sizeClass}" viewBox="0 0 24 24" fill="none">
                        <path d="M6.5 14h10.5a3.8 3.8 0 000-7.6h-.5a5.2 5.2 0 00-10.1 1.2A3.2 3.2 0 006.5 14z" fill="#cbd5e1"/>
                        <path d="M13 13l-3 5h3l-1 4 4-6h-3l1-3z" fill="#fde047"/>
                    </svg>`;
                default:
                    return `<svg class="${sizeClass}" viewBox="0 0 24 24" fill="none">
                        <path d="M6.5 18h10.5a4 4 0 000-8h-.6a5.4 5.4 0 00-10.5 1.2A3.4 3.4 0 006.5 18z" fill="#f1f5f9"/>
                    </svg>`;
            }
        }

        function getWindDirection(deg) {
            const dirs = ['Pn', 'Pn-Wsch', 'Wsch', 'Pd-Wsch', 'Pd', 'Pd-Zach', 'Zach', 'Pn-Zach'];
            return dirs[Math.round(deg / 45) % 8];
        }

        function getUvLabel(uv) {
            if (uv <= 2) return 'Niski';
            if (uv <= 5) return 'Umiarkowany';
            if (uv <= 7) return 'Wysoki';
            if (uv <= 10) return 'Bardzo wysoki';
            return 'Ekstremalny';
        }

        function showToast(msg, duration = 4000) {
            clearTimeout(toastTimer);
            statusToast.textContent = msg;
            statusToast.classList.remove('hidden');
            toastTimer = setTimeout(() => statusToast.classList.add('hidden'), duration);
        }

        function saveCity(city) {
            try {
                localStorage.setItem('weatherAppLastCity', JSON.stringify(city));
            } catch (e) {
                console.warn('Nie udało się zapisać miasta:', e);
            }
        }

        function getSavedCity() {
            try {
                const raw = localStorage.getItem('weatherAppLastCity');
                if (!raw) return DEFAULT_CITY;
                const parsed = JSON.parse(raw);
                if (typeof parsed.latitude === 'number' && typeof parsed.longitude === 'number' && parsed.name) {
                    return parsed;
                }
                return DEFAULT_CITY;
            } catch (e) {
                return DEFAULT_CITY;
            }
        }

        function buildForecastUrl(lat, lon, days) {
            return `https://api.open-meteo.com/v1/forecast?latitude=${lat}&longitude=${lon}`
                + `&current=temperature_2m,relative_humidity_2m,apparent_temperature,is_day,precipitation,weather_code,surface_pressure,wind_speed_10m,wind_direction_10m`
                + `&hourly=temperature_2m,precipitation_probability,precipitation,weather_code,uv_index,is_day`
                + `&daily=weather_code,temperature_2m_max,temperature_2m_min,uv_index_max,precipitation_probability_max`
                + `&forecast_days=${days}`
                + `&timezone=auto`;
        }

        // Pobieranie pogody z 10s timeoutem i automatycznym fallbackiem 15 dni -> 7 dni
        async function fetchWeather(lat, lon, cityName, showLoader = true) {
            if (showLoader) {
                loadingState.classList.remove('hidden');
                weatherContent.classList.add('hidden');
            }
            refreshIcon.classList.add('animate-spin');

            try {
                let data = null;
                let usedFallback = false;

                try {
                    const res15 = await fetchWithTimeout(buildForecastUrl(lat, lon, 15), 10000);
                    if (!res15.ok) throw new Error(`HTTP ${res15.status}`);
                    const json15 = await res15.json();
                    if (!json15 || !json15.current || !json15.hourly || !json15.daily) {
                        throw new Error('Brak wymaganych pól w odpowiedzi');
                    }
                    data = json15;
                } catch (err15) {
                    console.warn('Nie udało się pobrać 15 dni, ponawiam z 7 dniami:', err15);
                    usedFallback = true;
                    const res7 = await fetchWithTimeout(buildForecastUrl(lat, lon, 7), 10000);
                    if (!res7.ok) throw new Error(`Błąd serwera pogodowego (HTTP ${res7.status}).`);
                    const json7 = await res7.json();
                    if (!json7 || !json7.current || !json7.hourly || !json7.daily) {
                        throw new Error('Niekompletne dane z serwera pogodowego.');
                    }
                    data = json7;
                }

                currentCityState = { name: cityName, latitude: lat, longitude: lon };
                saveCity(currentCityState);
                renderWeather(data, cityName);

                if (usedFallback) {
                    showToast('Prognoza 15-dniowa chwilowo niedostępna – pokazuję 7 dni.');
                }
            } catch (err) {
                const msg = err.name === 'AbortError'
                    ? 'Przekroczono czas oczekiwania na dane (10 s). Spróbuj odświeżyć.'
                    : (err.message || 'Nie udało się pobrać danych pogodowych.');
                showToast(msg, 5000);
            } finally {
                // Loader jest ZAWSZE ukrywany niezależnie od wyniku
                loadingState.classList.add('hidden');
                refreshIcon.classList.remove('animate-spin');
            }
        }

        // Renderowanie danych pogodowych
        function renderWeather(data, cityName) {
            const current = data.current;
            const hourly = data.hourly;
            const daily = data.daily;

            applyWeatherTheme(current.weather_code, current.is_day);

            const info = getWeatherInfo(current.weather_code, current.is_day);
            document.getElementById('currentTemp').textContent = `${Math.round(current.temperature_2m)}°`;
            document.getElementById('mainWeatherIcon').innerHTML = getWeatherIconSvg(info.icon, 'w-16 h-16');
            document.getElementById('cityName').textContent = cityName;
            document.getElementById('weatherDesc').textContent = info.desc;
            document.getElementById('todayMax').textContent = `${Math.round(daily.temperature_2m_max[0])}°`;
            document.getElementById('todayMin').textContent = `${Math.round(daily.temperature_2m_min[0])}°`;
            document.getElementById('feelsLike').textContent = `${Math.round(current.apparent_temperature)}°`;

            const now = new Date();
            document.getElementById('currentDate').textContent = now.toLocaleDateString('pl-PL', {
                weekday: 'long', day: 'numeric', month: 'long'
            });

            // Indeks bieżącej godziny
            const currentHourStr = current.time.slice(0, 13);
            let startIdx = hourly.time.findIndex(t => t.startsWith(currentHourStr));
            if (startIdx === -1) startIdx = 0;

            // Kafelki szczegółów
            const currentUv = hourly.uv_index[startIdx] ?? 0;
            document.getElementById('uvVal').textContent = currentUv.toFixed(1);
            document.getElementById('uvLabel').textContent = getUvLabel(currentUv);
            const uvPct = Math.min(Math.max((currentUv / 11) * 100, 4), 96);
            document.getElementById('uvMarker').style.left = `calc(${uvPct}% - 5px)`;

            document.getElementById('humidityVal').textContent = current.relative_humidity_2m;
            document.getElementById('humidityDesc').textContent =
                current.relative_humidity_2m > 75 ? 'Wysoka wilgotność' :
                current.relative_humidity_2m < 35 ? 'Suche powietrze' : 'Komfortowa';

            document.getElementById('windSpeed').textContent = Math.round(current.wind_speed_10m);
            document.getElementById('windDir').textContent = `Kierunek: ${getWindDirection(current.wind_direction_10m)}`;

            document.getElementById('pressureVal').textContent = Math.round(current.surface_pressure);
            document.getElementById('pressureDesc').textContent =
                current.surface_pressure < 1005 ? 'Niskie ciśnienie' :
                current.surface_pressure > 1020 ? 'Wysokie ciśnienie' : 'W normie';

            document.getElementById('precipVal').textContent = current.precipitation.toFixed(1);
            document.getElementById('precipProb').textContent = `Szansa: ${hourly.precipitation_probability[startIdx] ?? 0}%`;

            document.getElementById('feelsLikeTile').textContent = `${Math.round(current.apparent_temperature)}°`;
            document.getElementById('feelsLikeDesc').textContent =
                current.apparent_temperature < current.temperature_2m - 2 ? 'Chłodniej od wskazań' :
                current.apparent_temperature > current.temperature_2m + 2 ? 'Cieplej od wskazań' : 'Zbliżona do realnej';

            // Oś godzinowa (24h)
            const next24Labels = [];
            const next24Temps = [];
            const next24RainProb = [];
            const hourlyStrip = document.getElementById('hourlyStrip');
            hourlyStrip.innerHTML = '';

            for (let i = startIdx; i < startIdx + 24 && i < hourly.time.length; i++) {
                const timeStr = hourly.time[i].slice(11, 16);
                const temp = Math.round(hourly.temperature_2m[i]);
                const rainProb = hourly.precipitation_probability[i] ?? 0;
                const wInfo = getWeatherInfo(hourly.weather_code[i], hourly.is_day[i]);

                next24Labels.push(i === startIdx ? 'Teraz' : timeStr);
                next24Temps.push(temp);
                next24RainProb.push(rainProb);

                const item = document.createElement('div');
                item.className = 'flex flex-col items-center justify-between min-w-[46px] shrink-0 gap-1.5';
                item.innerHTML = `
                    <span class="text-xs ${i === startIdx ? 'font-semibold text-white' : 'text-white/80'}">${i === startIdx ? 'Teraz' : timeStr}</span>
                    <div>${getWeatherIconSvg(wInfo.icon, 'w-7 h-7')}</div>
                    <span class="text-sm font-medium text-white">${temp}°</span>
                    <span class="flex items-center gap-0.5 text-[10px] ${rainProb > 0 ? 'text-sky-200 font-medium' : 'text-white/40'}">
                        <svg class="w-2.5 h-2.5" fill="currentColor" viewBox="0 0 20 20"><path d="M10 2S4 8.5 4 13a6 6 0 0012 0c0-4.5-6-11-6-11z"/></svg>
                        ${rainProb}%
                    </span>
                `;
                hourlyStrip.appendChild(item);
            }

            renderHourlySvgChart(next24Labels, next24Temps, next24RainProb);
            latestDailyData = daily;
            renderDailyForecast(daily);

            weatherContent.classList.remove('hidden');
        }

        // Lekki, samowystarczalny wykres SVG (temperatura + słupki opadów)
        function renderHourlySvgChart(labels, temps, rainProbs) {
            const container = document.getElementById('hourlyChartContainer');
            if (!container || temps.length === 0) return;

            const width = 360;
            const height = 132;
            const padX = 16;
            const padTop = 22;
            const padBottom = 24;
            const plotW = width - padX * 2;
            const plotH = height - padTop - padBottom;

            const minT = Math.min(...temps);
            const maxT = Math.max(...temps);
            const rangeT = Math.max(maxT - minT, 1);

            const stepX = temps.length > 1 ? plotW / (temps.length - 1) : plotW;

            const points = temps.map((t, i) => ({
                x: padX + i * stepX,
                y: padTop + (1 - (t - minT) / rangeT) * (plotH - 12),
                t,
                label: labels[i],
                rain: rainProbs[i] ?? 0
            }));

            // Ścieżka linii temperatury
            const lineD = points.map((p, i) => `${i === 0 ? 'M' : 'L'} ${p.x.toFixed(1)} ${p.y.toFixed(1)}`).join(' ');
            const areaD = `${lineD} L ${points[points.length - 1].x.toFixed(1)} ${(height - padBottom).toFixed(1)} L ${points[0].x.toFixed(1)} ${(height - padBottom).toFixed(1)} Z`;

            // Słupki szansy opadów
            const barW = Math.max(stepX * 0.48, 3);
            const barsSvg = points.map(p => {
                if (p.rain <= 0) return '';
                const bh = (p.rain / 100) * (plotH * 0.55);
                const by = height - padBottom - bh;
                return `<rect x="${(p.x - barW / 2).toFixed(1)}" y="${by.toFixed(1)}" width="${barW.toFixed(1)}" height="${bh.toFixed(1)}" rx="2" fill="rgba(186, 230, 253, 0.42)" />`;
            }).join('');

            // Etykiety temperatur i godzin co 4 godziny
            const labelsSvg = points.map((p, i) => {
                if (i % 4 !== 0 && i !== points.length - 1) return '';
                return `
                    <circle cx="${p.x.toFixed(1)}" cy="${p.y.toFixed(1)}" r="2.8" fill="#ffffff" />
                    <text x="${p.x.toFixed(1)}" y="${(p.y - 7).toFixed(1)}" text-anchor="middle" fill="#ffffff" font-size="10" font-weight="600">${p.t}°</text>
                    <text x="${p.x.toFixed(1)}" y="${height - 6}" text-anchor="middle" fill="rgba(255,255,255,0.75)" font-size="9.5">${p.label}</text>
                `;
            }).join('');

            container.innerHTML = `
                <svg viewBox="0 0 ${width} ${height}" class="w-full h-full overflow-visible" role="img" aria-label="Wykres temperatury i opadów na 24 godziny">
                    <defs>
                        <linearGradient id="tempFillGrad" x1="0" y1="0" x2="0" y2="1">
                            <stop offset="0%" stop-color="rgba(255,255,255,0.34)" />
                            <stop offset="100%" stop-color="rgba(255,255,255,0.0)" />
                        </linearGradient>
                    </defs>
                    <line x1="${padX}" y1="${height - padBottom}" x2="${width - padX}" y2="${height - padBottom}" stroke="rgba(255,255,255,0.18)" stroke-width="1" />
                    ${barsSvg}
                    <path d="${areaD}" fill="url(#tempFillGrad)" />
                    <path d="${lineD}" fill="none" stroke="#ffffff" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" />
                    ${labelsSvg}
                </svg>
            `;
        }

        // Prognoza na 15 dni (lub 7 dni w przypadku fallbacku)
        function renderDailyForecast(daily) {
            const container = document.getElementById('dailyForecast');
            container.innerHTML = '';

            const totalDays = daily.time.length;
            const visibleDays = showAll15Days ? totalDays : Math.min(7, totalDays);

            const globalMin = Math.min(...daily.temperature_2m_min);
            const globalMax = Math.max(...daily.temperature_2m_max);
            const range = Math.max(globalMax - globalMin, 1);

            dailyTitle.textContent = `Prognoza na ${totalDays} dni`;
            dailyCountBadge.textContent = `${visibleDays} z ${totalDays} dni`;

            toggleDailyBtn.classList.toggle('hidden', totalDays <= 7);
            toggleDailyText.textContent = showAll15Days
                ? 'Zwiń do 7 dni'
                : `Pokaż wszystkie ${totalDays} dni`;
            toggleDailyIcon.style.transform = showAll15Days ? 'rotate(180deg)' : 'rotate(0deg)';

            for (let i = 0; i < visibleDays; i++) {
                const dateObj = new Date(daily.time[i]);
                let dayName = i === 0 ? 'Dzisiaj' : dateObj.toLocaleDateString('pl-PL', { weekday: 'short' });
                dayName = dayName.replace('.', '');
                dayName = dayName.charAt(0).toUpperCase() + dayName.slice(1);
                const shortDate = dateObj.toLocaleDateString('pl-PL', { day: '2-digit', month: '2-digit' });

                const min = Math.round(daily.temperature_2m_min[i]);
                const max = Math.round(daily.temperature_2m_max[i]);
                const rainProb = daily.precipitation_probability_max[i] ?? 0;
                const wInfo = getWeatherInfo(daily.weather_code[i], 1);

                const leftPct = ((daily.temperature_2m_min[i] - globalMin) / range) * 100;
                const widthPct = ((daily.temperature_2m_max[i] - daily.temperature_2m_min[i]) / range) * 100;

                const row = document.createElement('div');
                row.className = 'flex items-center justify-between py-2.5 gap-2';
                row.innerHTML = `
                    <div class="w-16 shrink-0">
                        <div class="text-sm font-medium text-white leading-tight">${dayName}</div>
                        <div class="text-[10px] text-white/65 leading-tight">${shortDate}</div>
                    </div>
                    <div class="flex items-center gap-1 w-12 text-xs text-sky-100 shrink-0">
                        <svg class="w-3 h-3 opacity-85" fill="currentColor" viewBox="0 0 20 20">
                            <path d="M10 2S4 8.5 4 13a6 6 0 0012 0c0-4.5-6-11-6-11z"/>
                        </svg>
                        <span>${rainProb}%</span>
                    </div>
                    <div class="w-7 flex justify-center shrink-0">${getWeatherIconSvg(wInfo.icon, 'w-6 h-6')}</div>
                    <div class="flex items-center gap-2 flex-1 max-w-[135px]">
                        <span class="text-xs text-white/75 w-7 text-right">${min}°</span>
                        <div class="flex-1 h-1.5 rounded-full temp-bar-track relative overflow-hidden">
                            <div class="absolute top-0 bottom-0 rounded-full temp-bar-fill" style="left: ${leftPct}%; width: ${Math.max(widthPct, 10)}%;"></div>
                        </div>
                        <span class="text-xs font-semibold text-white w-7">${max}°</span>
                    </div>
                `;
                container.appendChild(row);
            }
        }

        // Rozwijanie / zwijanie prognozy 15-dniowej
        toggleDailyBtn.addEventListener('click', () => {
            showAll15Days = !showAll15Days;
            if (latestDailyData) {
                renderDailyForecast(latestDailyData);
            }
        });

        // Otwieranie / zamykanie wyszukiwarki
        openSearchBtn.addEventListener('click', () => {
            searchOverlay.classList.remove('hidden');
            setTimeout(() => searchInput.focus(), 100);
        });
        closeSearchBtn.addEventListener('click', () => {
            searchOverlay.classList.add('hidden');
        });
        searchOverlay.addEventListener('click', (e) => {
            if (e.target === searchOverlay) searchOverlay.classList.add('hidden');
        });

        // Wyszukiwarka miast (Open-Meteo Geocoding API z 10s timeoutem)
        searchInput.addEventListener('input', (e) => {
            const query = e.target.value.trim();
            clearTimeout(searchTimeout);

            if (query.length < 2) {
                searchResults.innerHTML = '';
                return;
            }

            searchTimeout = setTimeout(async () => {
                try {
                    const res = await fetchWithTimeout(
                        `https://geocoding-api.open-meteo.com/v1/search?name=${encodeURIComponent(query)}&count=6&language=pl&format=json`,
                        10000
                    );
                    if (!res.ok) throw new Error('Błąd wyszukiwania');
                    const data = await res.json();

                    if (!data.results || data.results.length === 0) {
                        searchResults.innerHTML = `<div class="p-4 text-xs text-white/65 text-center">Nie znaleziono miasta</div>`;
                    } else {
                        searchResults.innerHTML = data.results.map(city => {
                            const region = [city.admin1, city.country].filter(Boolean).join(', ');
                            const safeName = city.name.replace(/'/g, "\\'");
                            return `
                                <button type="button" class="w-full text-left px-4 py-3 hover:bg-white/10 transition flex items-center justify-between"
                                    onclick="selectCity(${city.latitude}, ${city.longitude}, '${safeName}')">
                                    <div>
                                        <p class="text-sm font-medium text-white">${city.name}</p>
                                        <p class="text-[11px] text-white/65">${region}</p>
                                    </div>
                                    <svg class="w-4 h-4 text-white/50" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                        <path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7"/>
                                    </svg>
                                </button>
                            `;
                        }).join('');
                    }
                } catch (err) {
                    searchResults.innerHTML = `<div class="p-4 text-xs text-rose-300 text-center">Błąd lub przekroczony czas wyszukiwania</div>`;
                }
            }, 350);
        });

        window.selectCity = function(lat, lon, name) {
            searchInput.value = '';
            searchResults.innerHTML = '';
            searchOverlay.classList.add('hidden');
            fetchWeather(lat, lon, name, true);
        };

        // Odświeżanie bieżącej lokalizacji
        refreshBtn.addEventListener('click', () => {
            const target = currentCityState || getSavedCity();
            fetchWeather(target.latitude, target.longitude, target.name, false);
        });

        // Ręczny przycisk GPS (timeout 5 sekund)
        gpsBtn.addEventListener('click', () => {
            if (!navigator.geolocation) {
                showToast('Twoja przeglądarka nie obsługuje geolokalizacji.');
                return;
            }
            showToast('Ustalanie lokalizacji GPS (maks. 5 s)...', 5000);
            navigator.geolocation.getCurrentPosition(
                (pos) => {
                    fetchWeather(pos.coords.latitude, pos.coords.longitude, 'Moja lokalizacja', true);
                },
                (err) => {
                    if (err.code === err.TIMEOUT) {
                        showToast('Przekroczono czas GPS (5 s). Zostało bieżące miasto.');
                    } else {
                        showToast('Brak dostępu do GPS. Zezwól na lokalizację lub wyszukaj miasto ręcznie.');
                    }
                },
                { timeout: 5000, maximumAge: 60000 }
            );
        });

        // Natychmiastowy start bez blokowania na GPS
        window.addEventListener('DOMContentLoaded', () => {
            const initialCity = getSavedCity();
            fetchWeather(initialCity.latitude, initialCity.longitude, initialCity.name, true);
        });
    </script>
</body>
</html>
