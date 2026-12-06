# Luisssss-svj.github.io
<!DOCTYPE html>
<html lang="es" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Magia Navideña Deluxe - Experiencia Interactiva</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Mountains of Christmas & Poppins -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Mountains+of+Christmas:wght@400;700&family=Poppins:ital,wght@0,300;0,400;0,500;0,600;0,700;1,400&display=swap" rel="stylesheet">

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Poppins', 'sans-serif'],
                        festive: ['"Mountains of Christmas"', 'cursive'],
                    },
                    colors: {
                        forest: {
                            950: '#04140B',
                            900: '#092416',
                            800: '#0F3823',
                        },
                        crimson: {
                            700: '#9B111E',
                            800: '#780A14',
                            900: '#4F050B',
                        },
                        gold: {
                            300: '#F8E7A1',
                            400: '#E5C158',
                            500: '#D4AF37',
                            600: '#AA8822',
                        }
                    }
                }
            }
        }
    </script>

    <style>
        body {
            background: radial-gradient(ellipse at top, #0F3823 0%, #092416 45%, #04140B 100%);
            color: #F8FAFC;
            overflow-x: hidden;
        }

        /* Paneles efecto cristal esmerilado */
        .glass-panel {
            background: rgba(9, 36, 22, 0.72);
            backdrop-filter: blur(14px);
            -webkit-backdrop-filter: blur(14px);
            border: 1px solid rgba(212, 175, 55, 0.28);
            box-shadow: 0 12px 32px -4px rgba(0, 0, 0, 0.55);
        }

        .gold-text-glow {
            text-shadow: 0 0 24px rgba(212, 175, 55, 0.55);
        }

        /* Animaciones de bombillas de guirnalda */
        @keyframes bulbGlowA {
            0%, 100% { opacity: 1; transform: scale(1.05); filter: brightness(1.3); }
            50% { opacity: 0.35; transform: scale(0.9); filter: brightness(0.65); }
        }
        @keyframes bulbGlowB {
            0%, 100% { opacity: 0.35; transform: scale(0.9); filter: brightness(0.65); }
            50% { opacity: 1; transform: scale(1.05); filter: brightness(1.3); }
        }
        .lights-active .bulb-a { animation: bulbGlowA 2s infinite ease-in-out; }
        .lights-active .bulb-b { animation: bulbGlowB 2.3s infinite ease-in-out; }
        .lights-off .bulb-a, .lights-off .bulb-b {
            opacity: 0.22 !important;
            filter: grayscale(80%) brightness(0.4) !important;
            box-shadow: none !important;
            animation: none !important;
        }

        /* Efecto 3D para las puertas del Calendario de Adviento */
        .advent-card {
            perspective: 1000px;
        }
        .advent-inner {
            position: relative;
            width: 100%;
            height: 100%;
            transition: transform 0.7s cubic-bezier(0.34, 1.56, 0.64, 1);
            transform-style: preserve-3d;
        }
        .advent-card.opened .advent-inner {
            transform: rotateY(180deg);
        }
        .advent-front, .advent-back {
            position: absolute;
            inset: 0;
            backface-visibility: hidden;
            -webkit-backface-visibility: hidden;
            border-radius: 1rem;
        }
        .advent-back {
            transform: rotateY(180deg);
        }

        /* Brillo animado en la estrella del árbol */
        @keyframes starPulse {
            0%, 100% { filter: drop-shadow(0 0 8px rgba(250, 204, 21, 0.8)); transform: scale(1); }
            50% { filter: drop-shadow(0 0 20px rgba(250, 204, 21, 1)); transform: scale(1.08); }
        }
        .tree-star-glow {
            transform-origin: 200px 42px;
            animation: starPulse 2.4s infinite ease-in-out;
        }

        /* Custom scrollbar */
        ::-webkit-scrollbar { width: 8px; }
        ::-webkit-scrollbar-track { background: #04140B; }
        ::-webkit-scrollbar-thumb { background: #9B111E; border-radius: 4px; border: 1px solid #D4AF37; }
    </style>
</head>
<body class="min-h-screen relative selection:bg-gold-500 selection:text-forest-950">

    <!-- Lienzo de Nieve y Fuegos Artificiales (No bloquea clics) -->
    <canvas id="fxCanvas" class="fixed inset-0 w-full h-full pointer-events-none z-20"></canvas>

    <!-- Guirnalda de Luces Superiores -->
    <div id="topGarland" class="lights-active fixed top-0 left-0 w-full z-30 pointer-events-none h-11 flex justify-around items-start px-2 border-t-4 border-forest-950"></div>

    <!-- Botón Flotante y Panel de Control de Ambiente Interactivo -->
    <div class="fixed bottom-4 left-4 z-40">
        <button id="toggleAtmosphereBtn" aria-label="Abrir controles de ambiente"
            class="flex items-center gap-2 px-4 py-3 rounded-full bg-crimson-700 hover:bg-crimson-800 border-2 border-gold-400 text-white font-semibold text-sm shadow-2xl transition-transform active:scale-95 cursor-pointer">
            <span class="text-lg">🎛️</span>
            <span class="hidden sm:inline">Ambiente & Música</span>
        </button>

        <!-- Panel Expandible -->
        <div id="atmospherePanel" class="hidden mt-3 w-80 sm:w-96 glass-panel rounded-3xl p-5 border-2 border-gold-400/60 shadow-2xl space-y-4">
            <div class="flex items-center justify-between border-b border-gold-400/25 pb-2.5">
                <h3 class="font-festive text-2xl font-bold text-gold-300 flex items-center gap-2">
                    <span>✨</span> Magia Ambiental
                </h3>
                <button id="closeAtmosphereBtn" class="text-slate-300 hover:text-white text-lg px-2 cursor-pointer">✕</button>
            </div>

            <!-- Control de Nieve -->
            <div class="space-y-1.5">
                <div class="flex justify-between text-xs font-medium text-slate-200">
                    <label for="snowIntensityRange">❄️ Intensidad de Nieve</label>
                    <span id="snowIntensityLabel" class="text-gold-400 font-semibold">Media (100)</span>
                </div>
                <input id="snowIntensityRange" type="range" min="0" max="250" value="100"
                    class="w-full accent-gold-500 cursor-pointer h-2 bg-forest-950 rounded-lg">
            </div>

            <!-- Botones Rápidos: Luces y Fuegos Artificiales -->
            <div class="grid grid-cols-2 gap-2.5">
                <button id="toggleLightsBtn" type="button"
                    class="py-2.5 px-3 rounded-xl bg-forest-950/90 hover:bg-forest-800 border border-gold-400/40 text-xs font-semibold text-gold-300 flex items-center justify-center gap-1.5 transition-colors cursor-pointer">
                    <span>💡</span> <span id="lightsBtnText">Apagar Luces</span>
                </button>
                <button id="launchFireworksBtn" type="button"
                    class="py-2.5 px-3 rounded-xl bg-gradient-to-r from-crimson-700 to-crimson-800 hover:from-crimson-800 hover:to-crimson-900 border border-gold-400/50 text-xs font-semibold text-white flex items-center justify-center gap-1.5 shadow-md active:scale-95 transition-transform cursor-pointer">
                    <span>🎆</span> <span>Fuegos Artificiales</span>
                </button>
            </div>

            <!-- Reproductor de Villancicos (Web Audio API) -->
            <div class="p-3.5 rounded-2xl bg-forest-950/85 border border-gold-400/30 space-y-3">
                <div class="flex items-center justify-between">
                    <span class="text-xs font-semibold text-gold-300 uppercase tracking-wider">🎶 Caja Musical Navideña</span>
                    <span id="musicStatusBadge" class="text-[11px] px-2 py-0.5 rounded-full bg-slate-800 text-slate-300">Pausado</span>
                </div>

                <select id="songSelector" aria-label="Elegir villancico"
                    class="w-full px-3 py-2 rounded-xl bg-forest-900 border border-gold-400/30 text-xs text-white focus:outline-none focus:border-gold-400">
                    <option value="jingle">🔔 Jingle Bells (Cascabeles)</option>
                    <option value="silent">🌟 Noche de Paz (Silent Night)</option>
                    <option value="wish">🎄 We Wish You a Merry Christmas</option>
                </select>

                <div class="flex items-center gap-3">
                    <button id="playPauseMusicBtn" type="button"
                        class="px-4 py-2 rounded-xl bg-gold-500 hover:bg-gold-400 text-forest-950 font-bold text-xs transition-colors cursor-pointer shrink-0">
                        ▶ Reproducir
                    </button>
                    <div class="flex-1 flex items-center gap-2">
                        <span class="text-xs">🔊</span>
                        <input id="volumeSlider" type="range" min="0" max="100" value="65" aria-label="Volumen"
                            class="w-full accent-gold-500 cursor-pointer h-1.5 bg-forest-800 rounded-lg">
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- Navegación Superior -->
    <header class="relative z-30 pt-14 pb-4 px-4 sm:px-8 max-w-7xl mx-auto">
        <div class="glass-panel rounded-3xl px-5 py-3.5 flex flex-wrap items-center justify-between gap-4">
            <a href="#" class="flex items-center gap-3 group">
                <div class="w-10 h-10 rounded-full bg-gradient-to-br from-crimson-700 to-crimson-900 border-2 border-gold-400 flex items-center justify-center text-xl shadow-md group-hover:rotate-12 transition-transform">
                    🎄
                </div>
                <div>
                    <span class="font-festive text-2xl sm:text-3xl font-bold text-gold-300 tracking-wide block leading-none">Navidad Deluxe</span>
                    <span class="text-[11px] text-slate-300 tracking-widest uppercase">Aldea Interactiva</span>
                </div>
            </a>

            <nav class="flex flex-wrap items-center gap-2 sm:gap-4 text-xs sm:text-sm font-medium">
                <a href="#countdown" class="px-3 py-1.5 rounded-xl hover:bg-white/10 text-slate-200 hover:text-gold-300 transition-colors">⏳ Cuenta</a>
                <a href="#adviento" class="px-3 py-1.5 rounded-xl hover:bg-white/10 text-slate-200 hover:text-gold-300 transition-colors">📅 Adviento</a>
                <a href="#arbol" class="px-3 py-1.5 rounded-xl hover:bg-white/10 text-slate-200 hover:text-gold-300 transition-colors">🌲 Árbol</a>
                <a href="#postales" class="px-3 py-1.5 rounded-xl hover:bg-white/10 text-slate-200 hover:text-gold-300 transition-colors">🖼️ Postales</a>
                <a href="#minijuego" class="px-3 py-1.5 rounded-xl hover:bg-white/10 text-slate-200 hover:text-gold-300 transition-colors">🎮 Juego</a>
                <a href="#buzon" class="px-3 py-1.5 rounded-xl bg-crimson-700/80 hover:bg-crimson-700 border border-gold-400/50 text-white transition-colors">🎅 Carta</a>
            </nav>
        </div>
    </header>

    <!-- Contenedor Principal -->
    <main class="relative z-10 max-w-7xl mx-auto px-4 sm:px-8 pb-28 space-y-24">

        <!-- 1 & 2. HERO Y CUENTA REGRESIVA CON PROGRESO DE DICIEMBRE -->
        <section id="countdown" class="pt-6 sm:pt-10 text-center space-y-8">
            <div class="inline-flex items-center gap-2 px-4 py-1.5 rounded-full bg-crimson-800/80 border border-gold-400/50 text-gold-300 text-xs sm:text-sm font-medium shadow-lg">
                <span>✨ Bienvenido a la Celebración Navideña ✨</span>
            </div>

            <h1 class="font-festive text-5xl sm:text-7xl lg:text-8xl font-bold text-white gold-text-glow leading-tight max-w-4xl mx-auto">
                Vive la Magia de la <span class="text-gold-400">Navidad</span>
            </h1>

            <p class="text-slate-300 text-sm sm:text-lg max-w-2xl mx-auto">
                Abre las puertas del Calendario de Adviento, decora tu propio árbol, diseña tarjetas postales descargables y atrapa regalos con Santa.
            </p>

            <!-- Tarjeta Cuenta Regresiva -->
            <div class="glass-panel rounded-3xl p-6 sm:p-10 max-w-4xl mx-auto border-2 border-gold-400/40">
                <h2 id="countdownHeader" class="font-festive text-3xl sm:text-4xl text-gold-300 mb-6">
                    Cuenta Regresiva hacia Nochebuena y Navidad
                </h2>

                <div class="grid grid-cols-2 sm:grid-cols-4 gap-4 sm:gap-6 mb-8">
                    <div class="bg-forest-950/85 border border-gold-400/35 rounded-2xl p-4 sm:p-6 shadow-inner transform hover:scale-105 transition-transform">
                        <span id="cdDays" class="font-festive text-4xl sm:text-6xl font-bold text-gold-400 block">00</span>
                        <span class="text-xs uppercase tracking-widest text-slate-300 mt-1 block">Días</span>
                    </div>
                    <div class="bg-forest-950/85 border border-gold-400/35 rounded-2xl p-4 sm:p-6 shadow-inner transform hover:scale-105 transition-transform">
                        <span id="cdHours" class="font-festive text-4xl sm:text-6xl font-bold text-white block">00</span>
                        <span class="text-xs uppercase tracking-widest text-slate-300 mt-1 block">Horas</span>
                    </div>
                    <div class="bg-forest-950/85 border border-gold-400/35 rounded-2xl p-4 sm:p-6 shadow-inner transform hover:scale-105 transition-transform">
                        <span id="cdMinutes" class="font-festive text-4xl sm:text-6xl font-bold text-white block">00</span>
                        <span class="text-xs uppercase tracking-widest text-slate-300 mt-1 block">Minutos</span>
                    </div>
                    <div class="bg-forest-950/85 border border-gold-400/35 rounded-2xl p-4 sm:p-6 shadow-inner transform hover:scale-105 transition-transform">
                        <span id="cdSeconds" class="font-festive text-4xl sm:text-6xl font-bold text-crimson-700 bg-gold-300 rounded-xl px-2 inline-block">00</span>
                        <span class="text-xs uppercase tracking-widest text-slate-300 mt-1 block">Segundos</span>
                    </div>
                </div>

                <!-- Barra de Progreso de Diciembre -->
                <div class="max-w-2xl mx-auto space-y-2 text-left">
                    <div class="flex justify-between text-xs sm:text-sm font-medium">
                        <span class="text-gold-300">🎅 Progreso de Diciembre hacia Navidad</span>
                        <span id="decemberProgressText" class="text-white font-bold">0%</span>
                    </div>
                    <div class="w-full h-4 bg-forest-950 rounded-full p-0.5 border border-gold-400/30 overflow-hidden">
                        <div id="decemberProgressBar" class="h-full rounded-full bg-gradient-to-r from-crimson-700 via-gold-500 to-gold-300 transition-all duration-700" style="width: 0%"></div>
                    </div>
                </div>
            </div>
        </section>

        <!-- 3. CALENDARIO DE ADVIENTO INTERACTIVO (24 PUERTAS 3D) -->
        <section id="adviento" class="space-y-8">
            <div class="text-center max-w-2xl mx-auto space-y-2">
                <span class="text-gold-400 text-xs font-semibold uppercase tracking-widest">24 Sorpresas Mágicas</span>
                <h2 class="font-festive text-4xl sm:text-5xl font-bold text-gold-300">Calendario de Adviento 3D</h2>
                <p class="text-slate-300 text-sm sm:text-base">
                    Haz clic en cada puerta del 1 al 24 de diciembre para descubrir retos navideños, curiosidades y vales especiales. Tu progreso se guarda automáticamente.
                </p>
                <div class="pt-2 flex items-center justify-center gap-4 text-xs">
                    <span id="adventCounterBadge" class="px-3.5 py-1.5 rounded-full bg-forest-950 border border-gold-400/40 text-gold-300 font-semibold">
                        Puertas abiertas: 0 / 24
                    </span>
                    <button id="resetAdventBtn" type="button" class="text-slate-400 hover:text-gold-300 underline cursor-pointer">
                        Reiniciar puertas
                    </button>
                </div>
            </div>

            <!-- Cuadrícula 24 puertas -->
            <div id="adventGrid" class="grid grid-cols-2 sm:grid-cols-4 md:grid-cols-6 gap-3.5 sm:gap-4"></div>
        </section>

        <!-- 4. ÁRBOL DE NAVIDAD PERSONALIZABLE ("DECORA EL ÁRBOL") -->
        <section id="arbol" class="space-y-8">
            <div class="text-center max-w-2xl mx-auto space-y-2">
                <span class="text-gold-400 text-xs font-semibold uppercase tracking-widest">Taller de Decoración</span>
                <h2 class="font-festive text-4xl sm:text-5xl font-bold text-gold-300">Decora tu Árbol de Navidad</h2>
                <p class="text-slate-300 text-sm sm:text-base">
                    Selecciona un adorno de la paleta y haz clic sobre las ramas del árbol para colocarlo. ¡Personaliza también la estrella superior!
                </p>
            </div>

            <div class="glass-panel rounded-3xl p-6 sm:p-8 grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
                <!-- Panel de Herramientas de Decoración -->
                <div class="lg:col-span-5 space-y-6">
                    <div class="space-y-3">
                        <h3 class="font-festive text-2xl text-gold-300">1. Elige un Adorno</h3>
                        <div id="ornamentPalette" class="grid grid-cols-3 gap-2.5">
                            <button type="button" data-type="ball-red" class="ornament-btn active-ornament p-3 rounded-2xl bg-forest-950 border-2 border-gold-400 flex flex-col items-center gap-1 text-xs font-medium cursor-pointer">
                                <span class="text-2xl">🔴</span>
                                <span>Esfera Roja</span>
                            </button>
                            <button type="button" data-type="ball-gold" class="ornament-btn p-3 rounded-2xl bg-forest-950/70 border border-gold-400/30 hover:border-gold-400 flex flex-col items-center gap-1 text-xs font-medium cursor-pointer">
                                <span class="text-2xl">🟡</span>
                                <span>Esfera Dorada</span>
                            </button>
                            <button type="button" data-type="ball-blue" class="ornament-btn p-3 rounded-2xl bg-forest-950/70 border border-gold-400/30 hover:border-gold-400 flex flex-col items-center gap-1 text-xs font-medium cursor-pointer">
                                <span class="text-2xl">🔵</span>
                                <span>Esfera Azul</span>
                            </button>
                            <button type="button" data-type="candy" class="ornament-btn p-3 rounded-2xl bg-forest-950/70 border border-gold-400/30 hover:border-gold-400 flex flex-col items-center gap-1 text-xs font-medium cursor-pointer">
                                <span class="text-2xl">🍬</span>
                                <span>Bastón Dulce</span>
                            </button>
                            <button type="button" data-type="star-mini" class="ornament-btn p-3 rounded-2xl bg-forest-950/70 border border-gold-400/30 hover:border-gold-400 flex flex-col items-center gap-1 text-xs font-medium cursor-pointer">
                                <span class="text-2xl">⭐</span>
                                <span>Estrellita</span>
                            </button>
                            <button type="button" data-type="light-bulb" class="ornament-btn p-3 rounded-2xl bg-forest-950/70 border border-gold-400/30 hover:border-gold-400 flex flex-col items-center gap-1 text-xs font-medium cursor-pointer">
                                <span class="text-2xl">✨</span>
                                <span>Luz Mágica</span>
                            </button>
                        </div>
                    </div>

                    <div class="space-y-3">
                        <h3 class="font-festive text-2xl text-gold-300">2. Color de la Estrella Superior</h3>
                        <div class="flex flex-wrap gap-3">
                            <button type="button" onclick="setTreeStarColor('#FACC15')" class="px-3.5 py-2 rounded-xl bg-yellow-500/20 border border-yellow-400 text-xs font-semibold text-yellow-300 cursor-pointer">⭐ Dorada</button>
                            <button type="button" onclick="setTreeStarColor('#F8FAFC')" class="px-3.5 py-2 rounded-xl bg-slate-200/20 border border-slate-200 text-xs font-semibold text-white cursor-pointer">❄️ Plateada</button>
                            <button type="button" onclick="setTreeStarColor('#EF4444')" class="px-3.5 py-2 rounded-xl bg-red-500/20 border border-red-400 text-xs font-semibold text-red-300 cursor-pointer">❤️ Carmesí</button>
                            <button type="button" onclick="setTreeStarColor('#38BDF8')" class="px-3.5 py-2 rounded-xl bg-sky-500/20 border border-sky-400 text-xs font-semibold text-sky-300 cursor-pointer">💎 Hielo</button>
                        </div>
                    </div>

                    <div class="pt-2 flex flex-wrap gap-3">
                        <button id="randomizeTreeBtn" type="button"
                            class="flex-1 py-3 px-4 rounded-2xl bg-gradient-to-r from-gold-500 to-gold-400 hover:from-gold-400 hover:to-gold-300 text-forest-950 font-bold text-xs sm:text-sm shadow-lg cursor-pointer transition-transform active:scale-95">
                            🪄 Decorar Automáticamente
                        </button>
                        <button id="clearTreeBtn" type="button"
                            class="py-3 px-4 rounded-2xl bg-crimson-800 hover:bg-crimson-700 border border-gold-400/40 text-white font-semibold text-xs sm:text-sm cursor-pointer transition-colors">
                            🗑️ Limpiar
                        </button>
                    </div>
                    <p class="text-xs text-slate-400">💡 Consejo: Haz clic sobre cualquier adorno puesto en el árbol para quitarlo individualmente.</p>
                </div>

                <!-- Lienzo SVG Interactivo del Árbol -->
                <div class="lg:col-span-7 flex flex-col items-center justify-center bg-forest-950/75 rounded-3xl p-4 sm:p-6 border border-gold-400/25 relative">
                    <svg id="christmasTreeSvg" viewBox="0 0 400 460" class="w-full max-w-md h-auto cursor-crosshair select-none drop-shadow-2xl">
                        <defs>
                            <radialGradient id="treeGrad1" cx="50%" cy="30%" r="70%">
                                <stop offset="0%" stop-color="#1E6B43"/>
                                <stop offset="100%" stop-color="#0B331E"/>
                            </radialGradient>
                            <radialGradient id="treeGrad2" cx="50%" cy="30%" r="70%">
                                <stop offset="0%" stop-color="#195E3A"/>
                                <stop offset="100%" stop-color="#082817"/>
                            </radialGradient>
                            <linearGradient id="trunkGrad" x1="0" y1="0" x2="1" y2="0">
                                <stop offset="0%" stop-color="#3E2212"/>
                                <stop offset="50%" stop-color="#5C341D"/>
                                <stop offset="100%" stop-color="#2E180C"/>
                            </linearGradient>
                        </defs>

                        <!-- Sombra en la nieve -->
                        <ellipse cx="200" cy="432" rx="135" ry="16" fill="rgba(0,0,0,0.45)"/>

                        <!-- Tronco -->
                        <rect x="176" y="375" width="48" height="56" rx="6" fill="url(#trunkGrad)"/>

                        <!-- Regalos decorativos en la base -->
                        <g>
                            <rect x="115" y="395" width="44" height="36" rx="5" fill="#9B111E" stroke="#D4AF37" stroke-width="1.5"/>
                            <rect x="134" y="395" width="6" height="36" fill="#D4AF37"/>
                            <rect x="115" y="410" width="44" height="6" fill="#D4AF37"/>

                            <rect x="242" y="400" width="40" height="32" rx="5" fill="#1D4ED8" stroke="#F8FAFC" stroke-width="1.5"/>
                            <rect x="259" y="400" width="6" height="32" fill="#F8FAFC"/>
                        </g>

                        <!-- Capas de Follaje del Árbol (Área clicable) -->
                        <g id="treeFoliageGroup">
                            <!-- Nivel inferior -->
                            <path d="M200 210 L65 380 Q200 402 335 380 Z" fill="url(#treeGrad2)" stroke="#062012" stroke-width="2"/>
                            <!-- Nivel medio -->
                            <path d="M200 130 L95 285 Q200 305 305 285 Z" fill="url(#treeGrad1)" stroke="#062012" stroke-width="2"/>
                            <!-- Nivel superior -->
                            <path d="M200 52 L125 185 Q200 202 275 185 Z" fill="url(#treeGrad2)" stroke="#062012" stroke-width="2"/>
                        </g>

                        <!-- Guirnaldas doradas decorativas sutiles -->
                        <path d="M145 155 Q200 180 255 155" fill="none" stroke="rgba(212,175,55,0.45)" stroke-width="3" stroke-dasharray="6 4" pointer-events="none"/>
                        <path d="M115 248 Q200 282 285 248" fill="none" stroke="rgba(212,175,55,0.45)" stroke-width="3" stroke-dasharray="6 4" pointer-events="none"/>
                        <path d="M88 342 Q200 382 312 342" fill="none" stroke="rgba(212,175,55,0.45)" stroke-width="3" stroke-dasharray="6 4" pointer-events="none"/>

                        <!-- Capa donde se agregan dinámicamente los adornos -->
                        <g id="ornamentsLayer"></g>

                        <!-- Estrella Superior -->
                        <polygon id="treeTopStar" class="tree-star-glow"
                            points="200,14 208,34 230,36 213,50 218,71 200,59 182,71 187,50 170,36 192,34"
                            fill="#FACC15" stroke="#FEF08A" stroke-width="1.5"/>
                    </svg>
                </div>
            </div>
        </section>

        <!-- 5. CREADOR DE TARJETAS POSTALES NAVIDEÑAS DESCARGABLES (CANVAS -> PNG) -->
        <section id="postales" class="space-y-8">
            <div class="text-center max-w-2xl mx-auto space-y-2">
                <span class="text-gold-400 text-xs font-semibold uppercase tracking-widest">Estudio Creativo</span>
                <h2 class="font-festive text-4xl sm:text-5xl font-bold text-gold-300">Creador de Tarjetas Postales</h2>
                <p class="text-slate-300 text-sm sm:text-base">
                    Diseña una postal navideña personalizada con vista previa en vivo y descárgala en formato PNG lista para enviar por WhatsApp o redes sociales.
                </p>
            </div>

            <div class="glass-panel rounded-3xl p-6 sm:p-8 grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
                <!-- Formulario de Personalización -->
                <div class="lg:col-span-5 space-y-4">
                    <div>
                        <label class="block text-xs font-semibold text-gold-300 uppercase tracking-wider mb-1.5">Tema de la Postal</label>
                        <div class="grid grid-cols-3 gap-2">
                            <button type="button" data-theme="crimson" class="postcard-theme-btn active-theme py-2.5 px-2 rounded-xl bg-crimson-800 border-2 border-gold-400 text-xs font-semibold text-white cursor-pointer">
                                🎄 Clásico Rojo
                            </button>
                            <button type="button" data-theme="starry" class="postcard-theme-btn py-2.5 px-2 rounded-xl bg-slate-900 border border-gold-400/30 text-xs font-semibold text-sky-200 cursor-pointer">
                                🌌 Noche Azul
                            </button>
                            <button type="button" data-theme="gold" class="postcard-theme-btn py-2.5 px-2 rounded-xl bg-amber-900/60 border border-gold-400/30 text-xs font-semibold text-gold-300 cursor-pointer">
                                ✨ Dorado Real
                            </button>
                        </div>
                    </div>

                    <div>
                        <label for="cardRecipient" class="block text-xs font-semibold text-gold-300 mb-1">Para (Destinatario)</label>
                        <input id="cardRecipient" type="text" maxlength="32" value="Familia y Amigos"
                            class="w-full px-4 py-2.5 rounded-xl bg-forest-950 border border-gold-400/35 text-sm text-white focus:outline-none focus:border-gold-400">
                    </div>

                    <div>
                        <label for="cardMessage" class="block text-xs font-semibold text-gold-300 mb-1">Mensaje Navideño</label>
                        <textarea id="cardMessage" rows="3" maxlength="140"
                            class="w-full px-4 py-2.5 rounded-xl bg-forest-950 border border-gold-400/35 text-sm text-white focus:outline-none focus:border-gold-400 resize-none">Que la paz, el amor y la alegría de esta Navidad iluminen cada rincón de tu hogar hoy y siempre.</textarea>
                    </div>

                    <div>
                        <label for="cardSender" class="block text-xs font-semibold text-gold-300 mb-1">Con cariño de (Remitente)</label>
                        <input id="cardSender" type="text" maxlength="32" value="Tu amigo secreto"
                            class="w-full px-4 py-2.5 rounded-xl bg-forest-950 border border-gold-400/35 text-sm text-white focus:outline-none focus:border-gold-400">
                    </div>

                    <button id="downloadPostcardBtn" type="button"
                        class="w-full py-3.5 px-5 rounded-2xl bg-gradient-to-r from-gold-500 to-gold-400 hover:from-gold-400 hover:to-gold-300 text-forest-950 font-bold text-sm shadow-xl flex items-center justify-center gap-2 cursor-pointer transition-transform active:scale-95">
                        <span>📥 Descargar Postal en PNG</span>
                    </button>
                </div>

                <!-- Vista Previa en Vivo sobre HTML5 Canvas -->
                <div class="lg:col-span-7 flex flex-col items-center justify-center">
                    <div class="w-full max-w-xl rounded-2xl overflow-hidden border-2 border-gold-400/60 shadow-2xl bg-forest-950">
                        <canvas id="postcardCanvas" width="800" height="500" class="w-full h-auto block"></canvas>
                    </div>
                    <span class="text-xs text-slate-400 mt-2">Vista previa en alta resolución (800 × 500 px)</span>
                </div>
            </div>
        </section>

        <!-- 6. MINI-JUEGO ARCADE NAVIDEÑO ("ATRAPA LOS REGALOS") -->
        <section id="minijuego" class="space-y-8">
            <div class="text-center max-w-2xl mx-auto space-y-2">
                <span class="text-gold-400 text-xs font-semibold uppercase tracking-widest">Diversión Arcade</span>
                <h2 class="font-festive text-4xl sm:text-5xl font-bold text-gold-300">Mini-Juego: Atrapa los Regalos</h2>
                <p class="text-slate-300 text-sm sm:text-base">
                    Mueve el trineo con las flechas del teclado (⬅️ ➡️), el ratón o deslizando tu dedo. ¡Atrapa regalos (+10) y estrellas (+25), y esquiva el carbón!
                </p>
            </div>

            <div class="glass-panel rounded-3xl p-4 sm:p-6 max-w-3xl mx-auto space-y-4 border-2 border-gold-400/40">
                <!-- Marcador Superior -->
                <div class="flex flex-wrap items-center justify-between gap-3 px-4 py-3 rounded-2xl bg-forest-950/90 border border-gold-400/30">
                    <div class="flex items-center gap-4 text-sm sm:text-base font-bold">
                        <span class="text-gold-300">Puntos: <span id="gameScore" class="text-white">0</span></span>
                        <span class="text-amber-400">Récord: <span id="gameHighScore" class="text-white">0</span></span>
                    </div>
                    <div id="gameLives" class="text-lg tracking-wider" aria-label="Vidas restantes">❤️❤️❤️</div>
                </div>

                <!-- Contenedor del Canvas del Juego -->
                <div class="relative rounded-2xl overflow-hidden border border-gold-400/30 bg-gradient-to-b from-slate-950 via-forest-950 to-forest-900">
                    <canvas id="gameCanvas" class="w-full h-80 sm:h-96 block touch-none"></canvas>

                    <!-- Pantalla Superpuesta de Inicio / Game Over -->
                    <div id="gameOverlay" class="absolute inset-0 bg-forest-950/85 backdrop-blur-sm flex flex-col items-center justify-center p-6 text-center space-y-4">
                        <div class="text-5xl">🛷🎁</div>
                        <h3 id="gameOverlayTitle" class="font-festive text-3xl sm:text-4xl font-bold text-gold-300">¡Ayuda a Santa a recoger regalos!</h3>
                        <p id="gameOverlaySubtitle" class="text-xs sm:text-sm text-slate-300 max-w-md">
                            Usa las teclas <strong>← / →</strong>, mueve el cursor o toca y arrastra dentro del área de juego.
                        </p>
                        <button id="startGameBtn" type="button"
                            class="px-7 py-3.5 rounded-2xl bg-gradient-to-r from-crimson-700 to-crimson-800 hover:from-crimson-800 hover:to-crimson-900 border-2 border-gold-400 text-white font-bold text-base shadow-xl cursor-pointer transition-transform active:scale-95">
                            🎮 ¡Comenzar Partida!
                        </button>
                    </div>
                </div>

                <!-- Controles Táctiles Opcionales para Móviles -->
                <div class="grid grid-cols-2 gap-3 sm:hidden">
                    <button id="touchLeftBtn" type="button" class="py-3.5 rounded-2xl bg-forest-950 border border-gold-400/40 text-xl font-bold active:bg-gold-500 active:text-forest-950 select-none">⬅️ Izquierda</button>
                    <button id="touchRightBtn" type="button" class="py-3.5 rounded-2xl bg-forest-950 border border-gold-400/40 text-xl font-bold active:bg-gold-500 active:text-forest-950 select-none">Derecha ➡️</button>
                </div>
            </div>
        </section>

        <!-- 7. BUZÓN MÁGICO DE SANTA CLAUS CON CERTIFICADO OFICIAL -->
        <section id="buzon" class="max-w-4xl mx-auto space-y-8">
            <div class="text-center space-y-2">
                <span class="text-gold-400 text-xs font-semibold uppercase tracking-widest">Correo Exprés del Polo Norte</span>
                <h2 class="font-festive text-4xl sm:text-5xl font-bold text-gold-300">Buzón Mágico de Santa Claus</h2>
                <p class="text-slate-300 text-sm sm:text-base">
                    Envía tu carta con tus deseos de este año y recibe al instante un Certificado Oficial firmado por Santa Claus que podrás guardar.
                </p>
            </div>

            <div class="glass-panel rounded-3xl p-6 sm:p-10 border-2 border-gold-400/45">
                <!-- Formulario de Carta -->
                <form id="santaMailForm" class="space-y-5">
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
                        <div>
                            <label for="childName" class="block text-xs font-semibold text-gold-300 uppercase tracking-wider mb-1.5">Tu Nombre Completo</label>
                            <input id="childName" type="text" required placeholder="Ej. Valentina López"
                                class="w-full px-4 py-3 rounded-2xl bg-forest-950 border border-gold-400/35 text-white placeholder-slate-400 focus:outline-none focus:border-gold-400">
                        </div>
                        <div>
                            <label for="childLocation" class="block text-xs font-semibold text-gold-300 uppercase tracking-wider mb-1.5">Tu Ciudad y País</label>
                            <input id="childLocation" type="text" required placeholder="Ej. Campeche, México"
                                class="w-full px-4 py-3 rounded-2xl bg-forest-950 border border-gold-400/35 text-white placeholder-slate-400 focus:outline-none focus:border-gold-400">
                        </div>
                    </div>

                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
                        <div>
                            <label for="goodDeed" class="block text-xs font-semibold text-gold-300 uppercase tracking-wider mb-1.5">Una buena acción que hiciste este año</label>
                            <input id="goodDeed" type="text" required placeholder="Ej. Ayudé a mi familia y compartí con mis amigos"
                                class="w-full px-4 py-3 rounded-2xl bg-forest-950 border border-gold-400/35 text-white placeholder-slate-400 focus:outline-none focus:border-gold-400">
                        </div>
                        <div>
                            <label for="wishType" class="block text-xs font-semibold text-gold-300 uppercase tracking-wider mb-1.5">Tu Deseo Principal</label>
                            <input id="wishType" type="text" required placeholder="Ej. Salud para mi familia y un libro de aventuras"
                                class="w-full px-4 py-3 rounded-2xl bg-forest-950 border border-gold-400/35 text-white placeholder-slate-400 focus:outline-none focus:border-gold-400">
                        </div>
                    </div>

                    <div>
                        <label for="letterBody" class="block text-xs font-semibold text-gold-300 uppercase tracking-wider mb-1.5">Carta Personalizada para Santa</label>
                        <textarea id="letterBody" rows="3" required placeholder="Querido Santa Claus, este año quiero agradecer por..."
                            class="w-full px-4 py-3 rounded-2xl bg-forest-950 border border-gold-400/35 text-white placeholder-slate-400 focus:outline-none focus:border-gold-400 resize-none"></textarea>
                    </div>

                    <button type="submit"
                        class="w-full py-4 px-6 rounded-2xl bg-gradient-to-r from-crimson-700 via-crimson-800 to-crimson-900 hover:from-crimson-800 hover:to-crimson-700 border-2 border-gold-400 text-white font-bold text-base sm:text-lg shadow-2xl cursor-pointer transition-transform active:scale-98 flex items-center justify-center gap-2">
                        <span>📮 Enviar Carta al Taller de Santa</span>
                    </button>
                </form>

                <!-- Certificado Oficial Generado (Oculto inicialmente) -->
                <div id="officialCertificateSection" class="hidden space-y-6">
                    <div class="rounded-2xl overflow-hidden border-2 border-gold-400 shadow-2xl bg-amber-50">
                        <canvas id="certificateCanvas" width="900" height="620" class="w-full h-auto block"></canvas>
                    </div>

                    <div class="flex flex-wrap items-center justify-center gap-4">
                        <button id="downloadCertificateBtn" type="button"
                            class="px-6 py-3.5 rounded-2xl bg-gradient-to-r from-gold-500 to-gold-400 hover:from-gold-400 hover:to-gold-300 text-forest-950 font-bold text-sm shadow-xl cursor-pointer flex items-center gap-2">
                            <span>🏅 Descargar Certificado Oficial (PNG)</span>
                        </button>
                        <button id="writeAnotherLetterBtn" type="button"
                            class="px-5 py-3.5 rounded-2xl bg-forest-950 hover:bg-forest-800 border border-gold-400/40 text-gold-300 text-sm font-semibold cursor-pointer">
                            ✍️ Escribir otra carta
                        </button>
                    </div>
                </div>
            </div>
        </section>

    </main>

    <!-- Notificación Toast Flotante -->
    <div id="toastBox" class="fixed bottom-5 right-5 z-50 transform translate-y-24 opacity-0 transition-all duration-300 pointer-events-none">
        <div class="px-5 py-3 rounded-2xl bg-gold-400 text-forest-950 font-bold text-xs sm:text-sm shadow-2xl flex items-center gap-2 border border-white">
            <span>🎄</span>
            <span id="toastText">¡Acción completada!</span>
        </div>
    </div>

    <!-- Pie de página -->
    <footer class="relative z-10 border-t border-gold-400/25 bg-forest-950/95 py-8 px-4 text-center text-slate-400 text-xs sm:text-sm">
        <p class="font-festive text-2xl text-gold-300 mb-1">¡Feliz Navidad y Próspero Año Nuevo!</p>
        <p>Aldea Interactiva Navidad Deluxe • Diseñada con espíritu festivo y magia invernal ✨</p>
    </footer>

    <!-- JAVASCRIPT INTEGRADO COMPLETO -->
    <script>
        /* ==========================================================================
           UTILIDAD GLOBAL DE NOTIFICACIONES TOAST
           ========================================================================== */
        function showToast(msg) {
            const box = document.getElementById('toastBox');
            const text = document.getElementById('toastText');
            if (!box || !text) return;
            text.textContent = msg;
            box.classList.remove('translate-y-24', 'opacity-0');
            setTimeout(() => box.classList.add('translate-y-24', 'opacity-0'), 3000);
        }

        /* ==========================================================================
           1. AMBIENTE INTERACTIVO: GUIRNALDA, NIEVE, FUEGOS ARTIFICIALES Y MÚSICA
           ========================================================================== */
        function buildGarlandLights() {
            const garland = document.getElementById('topGarland');
            if (!garland) return;
            garland.innerHTML = '';
            const palette = [
                { c: '#EF4444', g: '0 4px 14px #EF4444' },
                { c: '#FACC15', g: '0 4px 14px #FACC15' },
                { c: '#10B981', g: '0 4px 14px #10B981' },
                { c: '#38BDF8', g: '0 4px 14px #38BDF8' }
            ];
            const total = Math.max(10, Math.floor(window.innerWidth / 52));
            for (let i = 0; i < total; i++) {
                const item = palette[i % palette.length];
                const wrap = document.createElement('div');
                wrap.className = 'flex flex-col items-center';
                wrap.innerHTML = `
                    <div class="w-2.5 h-2 bg-slate-900 rounded-t-sm"></div>
                    <div class="w-3.5 h-5 rounded-full ${i % 2 === 0 ? 'bulb-a' : 'bulb-b'}" style="background:${item.c}; box-shadow:${item.g};"></div>
                `;
                garland.appendChild(wrap);
            }
        }

        // Sistema combinado de Nieve + Fuegos Artificiales en Canvas
        const fxState = {
            snowCount: 100,
            snowflakes: [],
            fireworks: [],
            particles: []
        };

        function syncSnowflakes(width, height) {
            while (fxState.snowflakes.length < fxState.snowCount) {
                fxState.snowflakes.push({
                    x: Math.random() * width,
                    y: Math.random() * height,
                    r: Math.random() * 3.2 + 1,
                    vy: Math.random() * 1.3 + 0.45,
                    vx: Math.random() * 0.6 - 0.3,
                    alpha: Math.random() * 0.65 + 0.25
                });
            }
            if (fxState.snowflakes.length > fxState.snowCount) {
                fxState.snowflakes.length = fxState.snowCount;
            }
        }

        function launchChristmasFireworks(burstCount = 5) {
            const width = window.innerWidth;
            const height = window.innerHeight;
            const colors = ['#EF4444', '#FACC15', '#10B981', '#38BDF8', '#F472B6', '#FDE047'];

            for (let b = 0; b < burstCount; b++) {
                setTimeout(() => {
                    const cx = width * (0.2 + Math.random() * 0.6);
                    const cy = height * (0.15 + Math.random() * 0.35);
                    const color = colors[Math.floor(Math.random() * colors.length)];
                    const count = 48;
                    for (let i = 0; i < count; i++) {
                        const angle = (Math.PI * 2 * i) / count;
                        const speed = 1.8 + Math.random() * 3.8;
                        fxState.particles.push({
                            x: cx,
                            y: cy,
                            vx: Math.cos(angle) * speed,
                            vy: Math.sin(angle) * speed,
                            alpha: 1,
                            color: color,
                            size: 2.2 + Math.random() * 2
                        });
                    }
                }, b * 280);
            }
            showToast("🎆 ¡Fuegos artificiales navideños lanzados!");
        }

        function initAtmosphereCanvas() {
            const canvas = document.getElementById('fxCanvas');
            if (!canvas) return;
            const ctx = canvas.getContext('2d');
            let w = canvas.width = window.innerWidth;
            let h = canvas.height = window.innerHeight;

            syncSnowflakes(w, h);

            window.addEventListener('resize', () => {
                w = canvas.width = window.innerWidth;
                h = canvas.height = window.innerHeight;
                syncSnowflakes(w, h);
                buildGarlandLights();
            });

            function loop() {
                ctx.clearRect(0, 0, w, h);

                // Dibujar nieve
                for (let f of fxState.snowflakes) {
                    ctx.beginPath();
                    ctx.arc(f.x, f.y, f.r, 0, Math.PI * 2);
                    ctx.fillStyle = `rgba(248, 250, 252, ${f.alpha})`;
                    ctx.fill();

                    f.y += f.vy;
                    f.x += f.vx + Math.sin(f.y * 0.012) * 0.25;
                    if (f.y > h) { f.y = -5; f.x = Math.random() * w; }
                    if (f.x > w) f.x = 0;
                    if (f.x < 0) f.x = w;
                }

                // Dibujar partículas de fuegos artificiales
                for (let i = fxState.particles.length - 1; i >= 0; i--) {
                    const p = fxState.particles[i];
                    ctx.save();
                    ctx.globalAlpha = Math.max(0, p.alpha);
                    ctx.beginPath();
                    ctx.arc(p.x, p.y, p.size, 0, Math.PI * 2);
                    ctx.fillStyle = p.color;
                    ctx.shadowBlur = 10;
                    ctx.shadowColor = p.color;
                    ctx.fill();
                    ctx.restore();

                    p.x += p.vx;
                    p.y += p.vy;
                    p.vy += 0.045; // Gravedad suave
                    p.vx *= 0.985;
                    p.alpha -= 0.015;

                    if (p.alpha <= 0) {
                        fxState.particles.splice(i, 1);
                    }
                }

                requestAnimationFrame(loop);
            }
            loop();
        }

        // Reproductor de Villancicos con 3 melodías (Web Audio API)
        const musicEngine = {
            ctx: null,
            playing: false,
            timer: null,
            step: 0,
            volume: 0.65,
            currentSong: 'jingle',
            notes: {
                C4: 261.63, D4: 293.66, E4: 329.63, F4: 349.23, G4: 392.00, A4: 440.00, B4: 493.88,
                C5: 523.25, D5: 587.33, E5: 659.25, F5: 698.46, REST: 0
            },
            songs: {
                jingle: [
                    ['E4', 0.25], ['E4', 0.25], ['E4', 0.5],
                    ['E4', 0.25], ['E4', 0.25], ['E4', 0.5],
                    ['E4', 0.25], ['G4', 0.25], ['C4', 0.35], ['D4', 0.15], ['E4', 0.85], ['REST', 0.15],
                    ['F4', 0.25], ['F4', 0.25], ['F4', 0.35], ['F4', 0.15],
                    ['F4', 0.25], ['E4', 0.25], ['E4', 0.25], ['E4', 0.25],
                    ['E4', 0.25], ['D4', 0.25], ['D4', 0.25], ['E4', 0.25], ['D4', 0.5], ['G4', 0.5]
                ],
                silent: [
                    ['G4', 0.55], ['A4', 0.2], ['G4', 0.35], ['E4', 0.9],
                    ['G4', 0.55], ['A4', 0.2], ['G4', 0.35], ['E4', 0.9],
                    ['D5', 0.65], ['D5', 0.35], ['B4', 0.9],
                    ['C5', 0.65], ['C5', 0.35], ['G4', 0.9],
                    ['A4', 0.65], ['A4', 0.35], ['C5', 0.55], ['B4', 0.2], ['A4', 0.35],
                    ['G4', 0.55], ['A4', 0.2], ['G4', 0.35], ['E4', 0.9]
                ],
                wish: [
                    ['D4', 0.3], ['G4', 0.3], ['G4', 0.18], ['A4', 0.18], ['G4', 0.18], ['F4', 0.18],
                    ['E4', 0.3], ['E4', 0.3], ['E4', 0.3],
                    ['A4', 0.3], ['A4', 0.18], ['B4', 0.18], ['A4', 0.18], ['G4', 0.18],
                    ['F4', 0.3], ['D4', 0.3], ['D4', 0.3],
                    ['B4', 0.3], ['B4', 0.18], ['C5', 0.18], ['B4', 0.18], ['A4', 0.18],
                    ['G4', 0.3], ['E4', 0.3], ['D4', 0.18], ['D4', 0.18],
                    ['E4', 0.3], ['A4', 0.3], ['F4', 0.3], ['G4', 0.75]
                ]
            },
            playTone(freq, dur) {
                if (!this.ctx || !freq) return;
                const now = this.ctx.currentTime;
                const osc = this.ctx.createOscillator();
                const gain = this.ctx.createGain();
                osc.type = 'sine';
                osc.frequency.setValueAtTime(freq * 1.5, now);

                const peak = Math.max(0.001, this.volume * 0.15);
                gain.gain.setValueAtTime(0.0001, now);
                gain.gain.exponentialRampToValueAtTime(peak, now + 0.03);
                gain.gain.exponentialRampToValueAtTime(0.0001, now + dur * 1.45);

                osc.connect(gain);
                gain.connect(this.ctx.destination);
                osc.start(now);
                osc.stop(now + dur * 1.5);
            },
            tick() {
                if (!this.playing) return;
                const seq = this.songs[this.currentSong] || this.songs.jingle;
                const [noteKey, dur] = seq[this.step];
                this.playTone(this.notes[noteKey], dur);

                this.step = (this.step + 1) % seq.length;
                const pause = this.step === 0 ? 750 : 0;
                this.timer = setTimeout(() => this.tick(), dur * 1000 + pause);
            },
            start() {
                if (!this.ctx) {
                    const AudioCtx = window.AudioContext || window.webkitAudioContext;
                    this.ctx = new AudioCtx();
                }
                if (this.ctx.state === 'suspended') this.ctx.resume();
                this.playing = true;
                this.step = 0;
                this.tick();
            },
            stop() {
                this.playing = false;
                clearTimeout(this.timer);
            }
        };

        function setupAtmosphereControls() {
            const toggleBtn = document.getElementById('toggleAtmosphereBtn');
            const closeBtn = document.getElementById('closeAtmosphereBtn');
            const panel = document.getElementById('atmospherePanel');
            const snowRange = document.getElementById('snowIntensityRange');
            const snowLabel = document.getElementById('snowIntensityLabel');
            const lightsBtn = document.getElementById('toggleLightsBtn');
            const lightsText = document.getElementById('lightsBtnText');
            const garland = document.getElementById('topGarland');
            const fireworksBtn = document.getElementById('launchFireworksBtn');

            const songSel = document.getElementById('songSelector');
            const playBtn = document.getElementById('playPauseMusicBtn');
            const volSlider = document.getElementById('volumeSlider');
            const statusBadge = document.getElementById('musicStatusBadge');

            toggleBtn.addEventListener('click', () => panel.classList.toggle('hidden'));
            closeBtn.addEventListener('click', () => panel.classList.add('hidden'));

            snowRange.addEventListener('input', (e) => {
                const val = parseInt(e.target.value, 10);
                fxState.snowCount = val;
                syncSnowflakes(window.innerWidth, window.innerHeight);
                let desc = val === 0 ? 'Sin nieve' : val < 70 ? 'Suave' : val < 160 ? 'Media' : 'Tormenta';
                snowLabel.textContent = `${desc} (${val})`;
            });

            let lightsOn = true;
            lightsBtn.addEventListener('click', () => {
                lightsOn = !lightsOn;
                if (lightsOn) {
                    garland.classList.remove('lights-off');
                    garland.classList.add('lights-active');
                    lightsText.textContent = 'Apagar Luces';
                } else {
                    garland.classList.remove('lights-active');
                    garland.classList.add('lights-off');
                    lightsText.textContent = 'Encender Luces';
                }
            });

            fireworksBtn.addEventListener('click', () => launchChristmasFireworks(6));

            playBtn.addEventListener('click', () => {
                if (!musicEngine.playing) {
                    musicEngine.start();
                    playBtn.textContent = '⏸ Pausar';
                    statusBadge.textContent = 'Sonando ♫';
                    statusBadge.className = 'text-[11px] px-2 py-0.5 rounded-full bg-gold-500 text-forest-950 font-bold';
                } else {
                    musicEngine.stop();
                    playBtn.textContent = '▶ Reproducir';
                    statusBadge.textContent = 'Pausado';
                    statusBadge.className = 'text-[11px] px-2 py-0.5 rounded-full bg-slate-800 text-slate-300';
                }
            });

            songSel.addEventListener('change', (e) => {
                musicEngine.currentSong = e.target.value;
                if (musicEngine.playing) {
                    musicEngine.stop();
                    musicEngine.start();
                }
            });

            volSlider.addEventListener('input', (e) => {
                musicEngine.volume = parseInt(e.target.value, 10) / 100;
            });
        }

        /* ==========================================================================
           2. CUENTA REGRESIVA EN TIEMPO REAL Y BARRA DE PROGRESO DE DICIEMBRE
           ========================================================================== */
        function updateCountdownAndProgress() {
            const now = new Date();
            let year = now.getFullYear();
            let xmas = new Date(year, 11, 25, 0, 0, 0);

            if (now.getMonth() === 11 && now.getDate() > 25) {
                xmas = new Date(year + 1, 11, 25, 0, 0, 0);
            }

            const daysEl = document.getElementById('cdDays');
            const hoursEl = document.getElementById('cdHours');
            const minsEl = document.getElementById('cdMinutes');
            const secsEl = document.getElementById('cdSeconds');
            const headerEl = document.getElementById('countdownHeader');

            if (now.getMonth() === 11 && now.getDate() === 25) {
                headerEl.textContent = "🎉 ¡Feliz Navidad! Hoy celebramos la magia 🎉";
                daysEl.textContent = hoursEl.textContent = minsEl.textContent = secsEl.textContent = "00";
            } else {
                const diff = xmas - now;
                daysEl.textContent = String(Math.floor(diff / 86400000)).padStart(2, '0');
                hoursEl.textContent = String(Math.floor((diff / 3600000) % 24)).padStart(2, '0');
                minsEl.textContent = String(Math.floor((diff / 60000) % 60)).padStart(2, '0');
                secsEl.textContent = String(Math.floor((diff / 1000) % 60)).padStart(2, '0');
            }

            // Progreso de diciembre (1 al 25 de diciembre)
            const decStart = new Date(year, 11, 1, 0, 0, 0);
            const decXmas = new Date(year, 11, 25, 0, 0, 0);
            let pct = 0;
            if (now >= decXmas && now.getMonth() === 11) {
                pct = 100;
            } else if (now >= decStart && now < decXmas) {
                pct = Math.min(100, Math.max(0, ((now - decStart) / (decXmas - decStart)) * 100));
            }
            const pctFormatted = pct.toFixed(1) + '%';
            document.getElementById('decemberProgressBar').style.width = pctFormatted;
            document.getElementById('decemberProgressText').textContent = pctFormatted;
        }

        /* ==========================================================================
           3. CALENDARIO DE ADVIENTO INTERACTIVO (24 PUERTAS 3D + LOCALSTORAGE)
           ========================================================================== */
        const adventSurprises = [
            { icon: '☕', title: 'Reto Cálido', text: 'Prepara un chocolate caliente con malvaviscos y brinda por diciembre.' },
            { icon: '🎶', title: 'Villancico', text: 'Canta o escucha tu villancico favorito a todo volumen hoy.' },
            { icon: '💌', title: 'Mensaje', text: 'Envía un mensaje bonito a alguien con quien no hablas hace tiempo.' },
            { icon: '🍪', title: 'Receta Dulce', text: 'Hornea o comparte galletas de jengibre o canela con alguien especial.' },
            { icon: '🎬', title: 'Cine Navideño', text: 'Vale por una noche de película clásica de Navidad con palomitas.' },
            { icon: '✨', title: 'Curiosidad', text: 'El primer árbol de Navidad iluminado con velas nació en Alemania en el siglo XVII.' },
            { icon: '🤝', title: 'Buena Acción', text: 'Haz un cumplido sincero a tres personas distintas durante el día.' },
            { icon: '🕯️', title: 'Momento Zen', text: 'Enciende una vela aromática de pino o vainilla y relájate 10 minutos.' },
            { icon: '📸', title: 'Recuerdo', text: 'Tómate una foto divertida usando algo rojo, verde o dorado.' },
            { icon: '🎁', title: 'Generosidad', text: 'Dona un juguete, abrigo o alimento a quien más lo necesite.' },
            { icon: '❄️', title: 'Dato Curioso', text: 'Cada copo de nieve tiene 6 lados y ninguno es idéntico a otro.' },
            { icon: '🤗', title: 'Vale Especial', text: 'Cupón válido por un abrazo gigante de 20 segundos sin soltar.' },
            { icon: '🌟', title: 'Frase', text: '"La Navidad no es una fecha, es un estado de la mente y del corazón."' },
            { icon: '🧦', title: 'Tradición', text: 'Usa tus calcetines más festivos o divertidos durante todo el día.' },
            { icon: '📖', title: 'Lectura', text: 'Lee un cuento breve de Navidad antes de dormir esta noche.' },
            { icon: '🦌', title: 'Curiosidad', text: 'Rodolfo el reno apareció por primera vez en un cuento navideño en 1939.' },
            { icon: '🎨', title: 'Creatividad', text: 'Dibuja una estrella o copo de nieve y pégalo cerca de tu ventana.' },
            { icon: '🍎', title: 'Brindis', text: 'Prueba una bebida caliente de manzana con canela y clavo.' },
            { icon: '📝', title: 'Gratitud', text: 'Escribe 3 cosas maravillosas que te sucedieron este año.' },
            { icon: '🎶', title: 'Dato Musical', text: '"Jingle Bells" fue la primera canción transmitida desde el espacio en 1965.' },
            { icon: '💫', title: 'Deseo', text: 'Mira las estrellas esta noche y pide un deseo para el año nuevo.' },
            { icon: '🎀', title: 'Detalle', text: 'Envuelve un pequeño regalo o nota escrita a mano con mucho cariño.' },
            { icon: '🎄', title: 'Víspera', text: 'Revisa que todas las luces del árbol brillen para recibir la Nochebuena.' },
            { icon: '🎅', title: '¡Nochebuena!', text: '¡Llegó la magia! Que la paz y la alegría abracen tu hogar esta noche.' }
        ];

        function initAdventCalendar() {
            const grid = document.getElementById('adventGrid');
            const badge = document.getElementById('adventCounterBadge');
            const resetBtn = document.getElementById('resetAdventBtn');
            const STORAGE_KEY = 'navidad_deluxe_advent_opened';

            let openedDoors = [];
            try {
                openedDoors = JSON.parse(localStorage.getItem(STORAGE_KEY)) || [];
            } catch (e) { openedDoors = []; }

            function updateBadge() {
                badge.textContent = `Puertas abiertas: ${openedDoors.length} / 24`;
            }

            function renderDoors() {
                grid.innerHTML = '';
                adventSurprises.forEach((item, idx) => {
                    const day = idx + 1;
                    const isOpened = openedDoors.includes(day);
                    const isGoldDoor = day % 6 === 0 || day === 24;

                    const card = document.createElement('div');
                    card.className = `advent-card h-36 sm:h-40 cursor-pointer select-none ${isOpened ? 'opened' : ''}`;
                    card.innerHTML = `
                        <div class="advent-inner">
                            <!-- Frente de la puerta -->
                            <div class="advent-front ${isGoldDoor ? 'bg-gradient-to-br from-gold-500 to-gold-600 text-forest-950 border-2 border-white/70' : 'bg-gradient-to-br from-crimson-700 to-crimson-900 text-gold-300 border-2 border-gold-400/50'} shadow-lg flex flex-col items-center justify-center p-3 hover:brightness-110 transition-all">
                                <span class="text-xs uppercase tracking-widest opacity-80">Diciembre</span>
                                <span class="font-festive text-4xl sm:text-5xl font-bold leading-none my-1">${day}</span>
                                <span class="text-[11px] opacity-90">Toca para abrir</span>
                            </div>
                            <!-- Interior revelado -->
                            <div class="advent-back bg-forest-950 border-2 border-gold-400 p-3 flex flex-col items-center justify-center text-center shadow-inner">
                                <span class="text-xl mb-1">${item.icon}</span>
                                <h4 class="font-bold text-gold-300 text-xs leading-tight mb-1">${item.title}</h4>
                                <p class="text-[11px] text-slate-200 leading-snug line-clamp-4">${item.text}</p>
                            </div>
                        </div>
                    `;

                    card.addEventListener('click', () => {
                        if (!card.classList.contains('opened')) {
                            card.classList.add('opened');
                            if (!openedDoors.includes(day)) {
                                openedDoors.push(day);
                                try { localStorage.setItem(STORAGE_KEY, JSON.stringify(openedDoors)); } catch (e) {}
                                updateBadge();
                            }
                            showToast(`🎁 ¡Puerta #${day} abierta: ${item.title}!`);
                        }
                    });

                    grid.appendChild(card);
                });
                updateBadge();
            }

            resetBtn.addEventListener('click', () => {
                openedDoors = [];
                try { localStorage.removeItem(STORAGE_KEY); } catch (e) {}
                renderDoors();
                showToast("Calendario de Adviento reiniciado.");
            });

            renderDoors();
        }

        /* ==========================================================================
           4. ÁRBOL DE NAVIDAD PERSONALIZABLE ("DECORA EL ÁRBOL")
           ========================================================================== */
        let selectedOrnamentType = 'ball-red';

        function setTreeStarColor(hexColor) {
            const star = document.getElementById('treeTopStar');
            if (star) star.setAttribute('fill', hexColor);
        }

        function createOrnamentSvgElement(type, x, y) {
            const ns = 'http://www.w3.org/2000/svg';
            const g = document.createElementNS(ns, 'g');
            g.setAttribute('transform', `translate(${x}, ${y})`);
            g.style.cursor = 'pointer';
            g.setAttribute('title', 'Clic para quitar adorno');

            if (type === 'ball-red' || type === 'ball-gold' || type === 'ball-blue') {
                const colors = {
                    'ball-red': ['#EF4444', '#991B1B'],
                    'ball-gold': ['#FACC15', '#B45309'],
                    'ball-blue': ['#38BDF8', '#1D4ED8']
                };
                const [mainC, darkC] = colors[type];
                const cap = document.createElementNS(ns, 'rect');
                cap.setAttribute('x', '-3'); cap.setAttribute('y', '-13');
                cap.setAttribute('width', '6'); cap.setAttribute('height', '4');
                cap.setAttribute('fill', '#D4AF37');

                const circle = document.createElementNS(ns, 'circle');
                circle.setAttribute('r', '10');
                circle.setAttribute('fill', mainC);
                circle.setAttribute('stroke', darkC);
                circle.setAttribute('stroke-width', '1.5');

                const shine = document.createElementNS(ns, 'circle');
                shine.setAttribute('cx', '-3'); shine.setAttribute('cy', '-3');
                shine.setAttribute('r', '2.5');
                shine.setAttribute('fill', 'rgba(255,255,255,0.65)');

                g.appendChild(cap);
                g.appendChild(circle);
                g.appendChild(shine);
            } else {
                const emojiMap = {
                    'candy': '🍬',
                    'star-mini': '⭐',
                    'light-bulb': '✨'
                };
                const txt = document.createElementNS(ns, 'text');
                txt.setAttribute('text-anchor', 'middle');
                txt.setAttribute('dominant-baseline', 'central');
                txt.setAttribute('font-size', '20');
                txt.textContent = emojiMap[type] || '⭐';
                g.appendChild(txt);
            }

            g.addEventListener('click', (e) => {
                e.stopPropagation();
                g.remove();
            });

            return g;
        }

        function initTreeDecorator() {
            const paletteBtns = document.querySelectorAll('.ornament-btn');
            const foliage = document.getElementById('treeFoliageGroup');
            const svg = document.getElementById('christmasTreeSvg');
            const layer = document.getElementById('ornamentsLayer');
            const clearBtn = document.getElementById('clearTreeBtn');
            const randomBtn = document.getElementById('randomizeTreeBtn');

            paletteBtns.forEach(btn => {
                btn.addEventListener('click', () => {
                    paletteBtns.forEach(b => {
                        b.classList.remove('border-2', 'border-gold-400', 'bg-forest-950');
                        b.classList.add('border', 'border-gold-400/30', 'bg-forest-950/70');
                    });
                    btn.classList.remove('border', 'border-gold-400/30', 'bg-forest-950/70');
                    btn.classList.add('border-2', 'border-gold-400', 'bg-forest-950');
                    selectedOrnamentType = btn.dataset.type;
                });
            });

            foliage.addEventListener('click', (e) => {
                const pt = svg.createSVGPoint();
                pt.x = e.clientX;
                pt.y = e.clientY;
                const svgP = pt.matrixTransform(svg.getScreenCTM().inverse());
                const ornament = createOrnamentSvgElement(selectedOrnamentType, Math.round(svgP.x), Math.round(svgP.y));
                layer.appendChild(ornament);
            });

            clearBtn.addEventListener('click', () => {
                layer.innerHTML = '';
                showToast("Árbol listo para volver a decorar.");
            });

            randomBtn.addEventListener('click', () => {
                layer.innerHTML = '';
                const types = ['ball-red', 'ball-gold', 'ball-blue', 'candy', 'star-mini', 'light-bulb'];
                const presetCoords = [
                    [200, 110], [180, 145], [222, 150], [160, 175], [240, 175],
                    [195, 200], [150, 225], [248, 225], [125, 260], [178, 255],
                    [225, 260], [275, 262], [155, 300], [202, 295], [246, 302],
                    [105, 345], [152, 340], [200, 350], [248, 342], [295, 348],
                    [130, 372], [270, 372]
                ];
                presetCoords.forEach(([x, y]) => {
                    const rndType = types[Math.floor(Math.random() * types.length)];
                    layer.appendChild(createOrnamentSvgElement(rndType, x, y));
                });
                showToast("🪄 ¡Árbol decorado automáticamente!");
            });

            // Decoración inicial acogedora
            randomBtn.click();
        }

        /* ==========================================================================
           5. CREADOR DE TARJETAS POSTALES NAVIDEÑAS DESCARGABLES (PNG)
           ========================================================================== */
        let currentPostcardTheme = 'crimson';

        function wrapCanvasText(ctx, text, x, y, maxWidth, lineHeight) {
            const words = text.split(' ');
            let line = '';
            let currentY = y;
            for (let n = 0; n < words.length; n++) {
                const testLine = line + words[n] + ' ';
                const metrics = ctx.measureText(testLine);
                if (metrics.width > maxWidth && n > 0) {
                    ctx.fillText(line.trim(), x, currentY);
                    line = words[n] + ' ';
                    currentY += lineHeight;
                } else {
                    line = testLine;
                }
            }
            ctx.fillText(line.trim(), x, currentY);
        }

        function renderPostcardCanvas() {
            const canvas = document.getElementById('postcardCanvas');
            if (!canvas) return;
            const ctx = canvas.getContext('2d');
            const w = canvas.width;
            const h = canvas.height;

            const recipient = document.getElementById('cardRecipient').value.trim() || 'Familia y Amigos';
            const message = document.getElementById('cardMessage').value.trim() || '¡Feliz Navidad y Próspero Año Nuevo!';
            const sender = document.getElementById('cardSender').value.trim() || 'Con cariño';

            // Fondos según plantilla
            const grad = ctx.createLinearGradient(0, 0, w, h);
            if (currentPostcardTheme === 'crimson') {
                grad.addColorStop(0, '#780A14');
                grad.addColorStop(0.5, '#9B111E');
                grad.addColorStop(1, '#4F050B');
            } else if (currentPostcardTheme === 'starry') {
                grad.addColorStop(0, '#09192F');
                grad.addColorStop(0.5, '#102A4C');
                grad.addColorStop(1, '#040D1A');
            } else {
                grad.addColorStop(0, '#2C2109');
                grad.addColorStop(0.5, '#4A3710');
                grad.addColorStop(1, '#1F1705');
            }
            ctx.fillStyle = grad;
            ctx.fillRect(0, 0, w, h);

            // Copos decorativos de fondo
            ctx.fillStyle = 'rgba(255, 255, 255, 0.14)';
            const decoCoords = [
                [80, 70, 5], [720, 85, 6], [130, 420, 4], [690, 410, 5],
                [400, 55, 4], [220, 90, 3], [590, 110, 4], [100, 250, 3], [710, 260, 4]
            ];
            decoCoords.forEach(([cx, cy, r]) => {
                ctx.beginPath();
                ctx.arc(cx, cy, r, 0, Math.PI * 2);
                ctx.fill();
            });

            // Marco dorado doble elegante
            ctx.strokeStyle = '#D4AF37';
            ctx.lineWidth = 6;
            ctx.strokeRect(22, 22, w - 44, h - 44);
            ctx.strokeStyle = 'rgba(248, 231, 161, 0.55)';
            ctx.lineWidth = 2;
            ctx.strokeRect(34, 34, w - 68, h - 68);

            // Encabezado festivo
            ctx.textAlign = 'center';
            ctx.fillStyle = '#F8E7A1';
            ctx.font = 'bold 54px "Mountains of Christmas", Georgia, serif';
            ctx.fillText('¡Feliz Navidad!', w / 2, 115);

            // Destinatario
            ctx.fillStyle = '#E5C158';
            ctx.font = '600 22px Poppins, sans-serif';
            ctx.fillText(`Para: ${recipient}`, w / 2, 168);

            // Línea divisoria dorada
            ctx.beginPath();
            ctx.moveTo(w / 2 - 140, 188);
            ctx.lineTo(w / 2 + 140, 188);
            ctx.strokeStyle = 'rgba(212, 175, 55, 0.6)';
            ctx.lineWidth = 2;
            ctx.stroke();

            // Cuerpo del mensaje
            ctx.fillStyle = '#FFFFFF';
            ctx.font = 'italic 24px Georgia, serif';
            wrapCanvasText(ctx, `"${message}"`, w / 2, 242, w - 160, 36);

            // Remitente
            ctx.fillStyle = '#F8E7A1';
            ctx.font = '600 22px Poppins, sans-serif';
            ctx.fillText(`Con cariño, ${sender}`, w / 2, 415);

            // Sello inferior
            ctx.fillStyle = 'rgba(212, 175, 55, 0.8)';
            ctx.font = '14px Poppins, sans-serif';
            ctx.fillText('✨ Felices Fiestas y Próspero Año Nuevo ✨', w / 2, 448);
        }

        function initPostcardCreator() {
            const themeBtns = document.querySelectorAll('.postcard-theme-btn');
            const inputs = ['cardRecipient', 'cardMessage', 'cardSender'];
            const downloadBtn = document.getElementById('downloadPostcardBtn');

            themeBtns.forEach(btn => {
                btn.addEventListener('click', () => {
                    themeBtns.forEach(b => {
                        b.classList.remove('border-2', 'border-gold-400');
                        b.classList.add('border', 'border-gold-400/30');
                    });
                    btn.classList.remove('border', 'border-gold-400/30');
                    btn.classList.add('border-2', 'border-gold-400');
                    currentPostcardTheme = btn.dataset.theme;
                    renderPostcardCanvas();
                });
            });

            inputs.forEach(id => {
                const el = document.getElementById(id);
                if (el) el.addEventListener('input', renderPostcardCanvas);
            });

            downloadBtn.addEventListener('click', () => {
                renderPostcardCanvas();
                const canvas = document.getElementById('postcardCanvas');
                const link = document.createElement('a');
                link.download = 'Postal_Navidena_Deluxe.png';
                link.href = canvas.toDataURL('image/png');
                link.click();
                showToast("📥 ¡Postal navideña descargada en PNG!");
            });

            // Esperar carga de fuentes para renderizar nítido
            if (document.fonts && document.fonts.ready) {
                document.fonts.ready.then(renderPostcardCanvas);
            } else {
                renderPostcardCanvas();
            }
        }

        /* ==========================================================================
           6. MINI-JUEGO ARCADE NAVIDEÑO ("ATRAPA LOS REGALOS")
           ========================================================================== */
        function initCatchGiftsGame() {
            const canvas = document.getElementById('gameCanvas');
            if (!canvas) return;
            const ctx = canvas.getContext('2d');
            const overlay = document.getElementById('gameOverlay');
            const overlayTitle = document.getElementById('gameOverlayTitle');
            const overlaySub = document.getElementById('gameOverlaySubtitle');
            const startBtn = document.getElementById('startGameBtn');
            const scoreEl = document.getElementById('gameScore');
            const highEl = document.getElementById('gameHighScore');
            const livesEl = document.getElementById('gameLives');
            const leftBtn = document.getElementById('touchLeftBtn');
            const rightBtn = document.getElementById('touchRightBtn');

            const RECORD_KEY = 'navidad_deluxe_game_record';
            let highScore = 0;
            try { highScore = parseInt(localStorage.getItem(RECORD_KEY), 10) || 0; } catch (e) {}
            highEl.textContent = highScore;

            let gameRunning = false;
            let score = 0;
            let lives = 3;
            let items = [];
            let spawnTimer = 0;
            let animId = null;

            const player = {
                x: 200,
                width: 78,
                height: 36,
                speed: 7,
                moveLeft: false,
                moveRight: false
            };

            function resizeGameCanvas() {
                const rect = canvas.getBoundingClientRect();
                canvas.width = rect.width || 640;
                canvas.height = rect.height || 360;
                player.x = Math.min(Math.max(player.x, 0), canvas.width - player.width);
            }
            resizeGameCanvas();
            window.addEventListener('resize', resizeGameCanvas);

            function updateHud() {
                scoreEl.textContent = score;
                highEl.textContent = highScore;
                livesEl.textContent = '❤️'.repeat(Math.max(0, lives)) + '🖤'.repeat(Math.max(0, 3 - lives));
            }

            function spawnFallingItem() {
                const roll = Math.random();
                let type = 'gift';
                let emoji = '🎁';
                let points = 10;
                if (roll > 0.78) {
                    type = 'coal';
                    emoji = '🪨';
                    points = 0;
                } else if (roll > 0.62) {
                    type = 'star';
                    emoji = '🌟';
                    points = 25;
                }

                items.push({
                    x: 24 + Math.random() * (canvas.width - 48),
                    y: -24,
                    size: 28,
                    vy: 2.5 + Math.random() * 2.2 + Math.min(3, score / 120),
                    type,
                    emoji,
                    points
                });
            }

            function endGame() {
                gameRunning = false;
                cancelAnimationFrame(animId);
                if (score > highScore) {
                    highScore = score;
                    try { localStorage.setItem(RECORD_KEY, String(highScore)); } catch (e) {}
                    updateHud();
                }
                overlayTitle.textContent = "¡Partida Terminada!";
                overlaySub.innerHTML = `Conseguiste <strong>${score} puntos</strong>. Récord actual: <strong>${highScore}</strong>.`;
                startBtn.textContent = "🔄 Jugar de Nuevo";
                overlay.classList.remove('hidden');
            }

            function gameLoop() {
                if (!gameRunning) return;
                ctx.clearRect(0, 0, canvas.width, canvas.height);

                // Suelo nevado
                ctx.fillStyle = '#E2E8F0';
                ctx.fillRect(0, canvas.height - 14, canvas.width, 14);

                // Movimiento jugador
                if (player.moveLeft) player.x -= player.speed;
                if (player.moveRight) player.x += player.speed;
                player.x = Math.max(0, Math.min(canvas.width - player.width, player.x));

                const playerY = canvas.height - 14 - player.height;

                // Dibujar Trineo / Saco de Santa
                ctx.fillStyle = '#9B111E';
                ctx.beginPath();
                ctx.roundRect(player.x, playerY + 10, player.width, player.height - 10, 10);
                ctx.fill();
                ctx.strokeStyle = '#D4AF37';
                ctx.lineWidth = 2.5;
                ctx.stroke();

                ctx.font = '26px sans-serif';
                ctx.textAlign = 'center';
                ctx.fillText('🛷', player.x + player.width / 2, playerY + 24);

                // Generar objetos
                spawnTimer++;
                const spawnRate = Math.max(24, 52 - Math.floor(score / 25));
                if (spawnTimer >= spawnRate) {
                    spawnFallingItem();
                    spawnTimer = 0;
                }

                // Actualizar y dibujar objetos
                for (let i = items.length - 1; i >= 0; i--) {
                    const it = items[i];
                    it.y += it.vy;

                    ctx.font = `${it.size}px sans-serif`;
                    ctx.textAlign = 'center';
                    ctx.fillText(it.emoji, it.x, it.y);

                    // Colisión con el trineo
                    const hitX = it.x > player.x - 10 && it.x < player.x + player.width + 10;
                    const hitY = it.y > playerY && it.y < playerY + player.height + 12;

                    if (hitX && hitY) {
                        if (it.type === 'coal') {
                            lives--;
                            updateHud();
                            if (lives <= 0) {
                                endGame();
                                return;
                            }
                        } else {
                            score += it.points;
                            if (score > highScore) {
                                highScore = score;
                                try { localStorage.setItem(RECORD_KEY, String(highScore)); } catch (e) {}
                            }
                            updateHud();
                        }
                        items.splice(i, 1);
                        continue;
                    }

                    if (it.y > canvas.height + 20) {
                        items.splice(i, 1);
                    }
                }

                animId = requestAnimationFrame(gameLoop);
            }

            startBtn.addEventListener('click', () => {
                resizeGameCanvas();
                score = 0;
                lives = 3;
                items = [];
                spawnTimer = 0;
                player.x = (canvas.width - player.width) / 2;
                updateHud();
                overlay.classList.add('hidden');
                gameRunning = true;
                gameLoop();
            });

            // Controles de Teclado
            window.addEventListener('keydown', (e) => {
                if (e.key === 'ArrowLeft' || e.key === 'a' || e.key === 'A') player.moveLeft = true;
                if (e.key === 'ArrowRight' || e.key === 'd' || e.key === 'D') player.moveRight = true;
            });
            window.addEventListener('keyup', (e) => {
                if (e.key === 'ArrowLeft' || e.key === 'a' || e.key === 'A') player.moveLeft = false;
                if (e.key === 'ArrowRight' || e.key === 'd' || e.key === 'D') player.moveRight = false;
            });

            // Controles de Ratón y Táctil sobre el Canvas
            function movePlayerToClientX(clientX) {
                const rect = canvas.getBoundingClientRect();
                const relX = clientX - rect.left;
                player.x = Math.max(0, Math.min(canvas.width - player.width, relX - player.width / 2));
            }
            canvas.addEventListener('mousemove', (e) => {
                if (gameRunning) movePlayerToClientX(e.clientX);
            });
            canvas.addEventListener('touchmove', (e) => {
                if (gameRunning && e.touches.length > 0) {
                    movePlayerToClientX(e.touches[0].clientX);
                }
            }, { passive: true });

            // Botones táctiles inferiores
            if (leftBtn && rightBtn) {
                leftBtn.addEventListener('touchstart', (e) => { e.preventDefault(); player.moveLeft = true; });
                leftBtn.addEventListener('touchend', () => { player.moveLeft = false; });
                rightBtn.addEventListener('touchstart', (e) => { e.preventDefault(); player.moveRight = true; });
                rightBtn.addEventListener('touchend', () => { player.moveRight = false; });
            }
        }

        /* ==========================================================================
           7. BUZÓN MÁGICO DE SANTA CLAUS CON CERTIFICADO OFICIAL DESCARGABLE
           ========================================================================== */
        function generateOfficialCertificate(data) {
            const canvas = document.getElementById('certificateCanvas');
            if (!canvas) return;
            const ctx = canvas.getContext('2d');
            const w = canvas.width;
            const h = canvas.height;

            // Fondo pergamino cálido
            const bg = ctx.createLinearGradient(0, 0, w, h);
            bg.addColorStop(0, '#FFFDF7');
            bg.addColorStop(1, '#F7EED3');
            ctx.fillStyle = bg;
            ctx.fillRect(0, 0, w, h);

            // Marcos ornamentales rojo y dorado
            ctx.strokeStyle = '#9B111E';
            ctx.lineWidth = 12;
            ctx.strokeRect(20, 20, w - 40, h - 40);

            ctx.strokeStyle = '#D4AF37';
            ctx.lineWidth = 4;
            ctx.strokeRect(36, 36, w - 72, h - 72);

            // Encabezado oficial
            ctx.textAlign = 'center';
            ctx.fillStyle = '#9B111E';
            ctx.font = 'bold 48px "Mountains of Christmas", Georgia, serif';
            ctx.fillText('Certificado Oficial del Polo Norte', w / 2, 105);

            ctx.fillStyle = '#AA8822';
            ctx.font = 'bold 15px Poppins, sans-serif';
            ctx.fillText('OFICINA CENTRAL DE SANTA CLAUS • LISTA DE PERSONAS EXTRAORDINARIAS', w / 2, 136);

            // Línea decorativa
            ctx.beginPath();
            ctx.moveTo(160, 155);
            ctx.lineTo(w - 160, 155);
            ctx.strokeStyle = '#D4AF37';
            ctx.lineWidth = 2;
            ctx.stroke();

            // Texto principal
            ctx.fillStyle = '#1E293B';
            ctx.font = '18px Poppins, sans-serif';
            ctx.fillText('Por medio de la presente se hace constar que:', w / 2, 198);

            // Nombre destacado
            ctx.fillStyle = '#092416';
            ctx.font = 'bold 44px "Mountains of Christmas", Georgia, serif';
            ctx.fillText(data.name, w / 2, 252);

            ctx.fillStyle = '#475569';
            ctx.font = 'italic 17px Poppins, sans-serif';
            ctx.fillText(`Residente de ${data.location}`, w / 2, 282);

            // Reconocimiento personalizado
            ctx.fillStyle = '#1E293B';
            ctx.font = '17px Poppins, sans-serif';
            const bodyParagraph = `Ha demostrado un corazón noble y generoso al "${data.goodDeed}". Santa Claus y sus duendes han recibido su carta y registrado su deseo especial: "${data.wish}".`;
            wrapCanvasText(ctx, bodyParagraph, w / 2, 330, w - 180, 28);

            // Sello dorado del Polo Norte (Izquierda)
            ctx.save();
            ctx.beginPath();
            ctx.arc(210, 505, 52, 0, Math.PI * 2);
            ctx.fillStyle = '#D4AF37';
            ctx.fill();
            ctx.lineWidth = 3;
            ctx.strokeStyle = '#9B111E';
            ctx.stroke();

            ctx.fillStyle = '#4F050B';
            ctx.font = 'bold 12px Poppins, sans-serif';
            ctx.fillText('SELLO REAL', 210, 496);
            ctx.fillText('POLO NORTE', 210, 512);
            ctx.fillText('★ APROBADO ★', 210, 528);
            ctx.restore();

            // Firma de Santa Claus (Derecha)
            ctx.fillStyle = '#9B111E';
            ctx.font = 'italic bold 34px "Mountains of Christmas", Georgia, serif';
            ctx.fillText('Santa Claus', 650, 505);

            ctx.beginPath();
            ctx.moveTo(540, 518);
            ctx.lineTo(760, 518);
            ctx.strokeStyle = '#64748B';
            ctx.lineWidth = 1.5;
            ctx.stroke();

            ctx.fillStyle = '#475569';
            ctx.font = '13px Poppins, sans-serif';
            ctx.fillText('Firma Oficial de San Nicolás', 650, 538);
        }

        function initSantaMailbox() {
            const form = document.getElementById('santaMailForm');
            const certSection = document.getElementById('officialCertificateSection');
            const downloadCertBtn = document.getElementById('downloadCertificateBtn');
            const writeAnotherBtn = document.getElementById('writeAnotherLetterBtn');

            form.addEventListener('submit', (e) => {
                e.preventDefault();
                const data = {
                    name: document.getElementById('childName').value.trim(),
                    location: document.getElementById('childLocation').value.trim(),
                    goodDeed: document.getElementById('goodDeed').value.trim(),
                    wish: document.getElementById('wishType').value.trim()
                };

                generateOfficialCertificate(data);
                form.classList.add('hidden');
                certSection.classList.remove('hidden');
                launchChristmasFireworks(4);
                showToast("🎅 ¡Carta recibida! Tu Certificado Oficial está listo.");
            });

            downloadCertBtn.addEventListener('click', () => {
                const canvas = document.getElementById('certificateCanvas');
                const link = document.createElement('a');
                link.download = 'Certificado_Oficial_Santa_Claus.png';
                link.href = canvas.toDataURL('image/png');
                link.click();
                showToast("🏅 ¡Certificado Oficial descargado!");
            });

            writeAnotherBtn.addEventListener('click', () => {
                form.reset();
                certSection.classList.add('hidden');
                form.classList.remove('hidden');
            });
        }

        /* ==========================================================================
           INICIALIZACIÓN GENERAL AL CARGAR LA PÁGINA
           ========================================================================== */
        window.addEventListener('DOMContentLoaded', () => {
            buildGarlandLights();
            initAtmosphereCanvas();
            setupAtmosphereControls();

            updateCountdownAndProgress();
            setInterval(updateCountdownAndProgress, 1000);

            initAdventCalendar();
            initTreeDecorator();
            initPostcardCreator();
            initCatchGiftsGame();
            initSantaMailbox();
        });
    </script>
</body>
</html>
