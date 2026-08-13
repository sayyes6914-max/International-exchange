<!-- ... existing code ... -->
    <!-- Header Navbar -->
    <header class="glass-panel sticky top-0 z-50 px-4 py-3 border-b border-slate-700/50 shadow-lg">
        <div class="max-w-7xl mx-auto flex flex-wrap items-center justify-between gap-2">
            <div class="flex items-center space-x-3">
                <div class="p-2 bg-amber-500/20 text-amber-400 rounded-lg border border-amber-500/30">
                    <i class="fa-solid fa-shapes text-xl"></i>
                </div>
                <div>
                    <h1 id="i18n-header-title" class="text-lg md:text-xl font-bold bg-gradient-to-r from-amber-200 via-yellow-400 to-amber-500 bg-clip-text text-transparent">
                        루브르 박물관 피라미드 닮음비 탐구
                    </h1>
                    <p id="i18n-header-subtitle" class="text-xs text-slate-400">입체도형의 닮음, 길이·넓이·부피비의 관계 입체 탐구</p>
                </div>
            </div>
            
            <div class="flex items-center space-x-2 text-xs md:text-sm">
                <div class="flex bg-slate-800/80 p-0.5 rounded-lg border border-slate-700/80 mr-1">
                    <button id="btn-lang-ko" onclick="setLanguage('ko')" class="px-2.5 py-1 rounded-md text-xs font-semibold bg-amber-500 text-slate-950 transition-all">🇰🇷 KO</button>
                    <button id="btn-lang-fr" onclick="setLanguage('fr')" class="px-2.5 py-1 rounded-md text-xs font-semibold text-slate-300 hover:text-white transition-all">🇫🇷 FR</button>
                </div>

                <button id="btn-mode-3d" onclick="switchView('3d')" class="px-3 py-1.5 rounded-md bg-amber-500 text-slate-950 font-medium hover:bg-amber-400 transition-all shadow-sm">
                    <i class="fa-solid fa-cube mr-1"></i> <span id="i18n-btn-3d">3D 시각화</span>
                </button>
                <button id="btn-mode-2d" onclick="switchView('2d')" class="px-3 py-1.5 rounded-md bg-slate-800 text-slate-300 hover:bg-slate-700 transition-all border border-slate-700">
                    <i class="fa-solid fa-vector-square mr-1"></i> <span id="i18n-btn-2d">2D 단면 비교</span>
                </button>
                <button onclick="openQuizModal()" class="px-3 py-1.5 rounded-md bg-indigo-600/80 text-white hover:bg-indigo-500 transition-all border border-indigo-500/40">
                    <i class="fa-solid fa-graduation-cap mr-1"></i> <span id="i18n-btn-quiz">개념 퀴즈</span>
                </button>
            </div>
        </div>
    </header>

    <!-- Main Content Grid -->
    <main class="max-w-7xl w-full mx-auto p-3 md:p-6 flex-grow grid grid-cols-1 lg:grid-cols-12 gap-6">
        
        <!-- Left Column: Visualizer Canvas Area (7 Cols) -->
        <section class="lg:col-span-7 flex flex-col space-y-4">
            <div class="glass-panel rounded-2xl p-4 flex-grow flex flex-col relative overflow-hidden min-h-[420px] lg:min-h-[520px]">
                
                <!-- Overlay Header Controls -->
                <div class="absolute top-6 left-6 z-10 flex flex-wrap gap-2 items-center">
                    <span class="px-3 py-1 bg-slate-900/80 text-amber-400 border border-amber-500/30 text-xs font-semibold rounded-full backdrop-blur">
                        <i class="fa-solid fa-eye mr-1"></i> <span id="current-view-title">3D 인터랙티브뷰</span>
                    </span>
                    <button onclick="resetCamera()" class="px-2.5 py-1 bg-slate-900/80 text-slate-300 hover:text-white text-xs rounded-full border border-slate-700 backdrop-blur transition-all">
                        <i class="fa-solid fa-arrow-rotate-left mr-1"></i> <span id="i18n-btn-reset">시점 초기화</span>
                    </button>
                    <button onclick="toggleWireframe()" class="px-2.5 py-1 bg-slate-900/80 text-slate-300 hover:text-white text-xs rounded-full border border-slate-700 backdrop-blur transition-all">
                        <i class="fa-solid fa-border-all mr-1"></i> <span id="i18n-btn-wireframe">와이어프레임</span>
                    </button>
                    <button onclick="toggleDimensions()" class="px-2.5 py-1 bg-slate-900/80 text-slate-300 hover:text-white text-xs rounded-full border border-slate-700 backdrop-blur transition-all">
                        <i class="fa-solid fa-ruler-combined mr-1"></i> <span id="i18n-btn-dimensions">치수 표시</span>
                    </button>
                </div>

                <!-- 3D Viewport Container -->
                <div id="viewport-3d" class="w-full h-full rounded-xl overflow-hidden relative flex-grow cursor-grab active:cursor-grabbing">
                    <div id="canvas-container" class="w-full h-full min-h-[380px]"></div>
                </div>

                <!-- 2D Viewport Container (Hidden by default) -->
                <div id="viewport-2d" class="hidden w-full h-full rounded-xl overflow-hidden relative flex-grow bg-slate-950/80 border border-slate-800 p-4">
                    <canvas id="canvas-2d" class="w-full h-full"></canvas>
                </div>

                <!-- Bottom Helper Instructions -->
                <div class="mt-3 flex items-center justify-between text-xs text-slate-400 px-1">
                    <span><i class="fa-solid fa-hand-pointer text-amber-400 mr-1"></i> <span id="i18n-help-rotate">회전: 마우스 드래그 / 확대: 스크롤</span></span>
                    <span class="hidden sm:inline"><i class="fa-solid fa-archway text-amber-400 mr-1"></i> <span id="i18n-help-location">파리 루브르 박물관 나폴레옹 광장</span></span>
                </div>
            </div>

            <!-- Preset Buttons & Quick Settings -->
            <div class="glass-panel rounded-2xl p-4 flex flex-wrap items-center justify-between gap-3">
                <div class="text-xs font-semibold text-slate-300 flex items-center">
                    <i class="fa-solid fa-sliders text-amber-400 mr-2 text-sm"></i> <span id="i18n-preset-title">프리셋 설정:</span>
                </div>
                <div class="flex flex-wrap gap-2 text-xs">
                    <button onclick="applyPreset('louvre')" class="px-3 py-1.5 bg-amber-500/20 text-amber-300 border border-amber-500/40 rounded-lg hover:bg-amber-500/30 transition-all font-medium">
                        <i class="fa-solid fa-landmark mr-1"></i> <span id="i18n-preset-louvre">실제 루브르 비율 (1 : 0.22)</span>
                    </button>
                    <button onclick="applyPreset('ratio_1_2')" class="px-3 py-1.5 bg-slate-800 text-slate-300 border border-slate-700 rounded-lg hover:bg-slate-700 transition-all">
                        <span id="i18n-preset-half">1 : 2 절반 비율</span>
                    </button>
                    <button onclick="applyPreset('ratio_1_3')" class="px-3 py-1.5 bg-slate-800 text-slate-300 border border-slate-700 rounded-lg hover:bg-slate-700 transition-all">
                        <span id="i18n-preset-third">1 : 3 비율</span>
                    </button>
                </div>
            </div>
        </section>

        <!-- Right Column: Mathematics Controls & Dynamic Calculations (5 Cols) -->
        <section class="lg:col-span-5 flex flex-col space-y-4">
            
            <!-- Controls Card -->
            <div class="glass-panel rounded-2xl p-5 flex flex-col space-y-4">
                <h2 class="text-base font-bold text-slate-100 flex items-center border-b border-slate-700/60 pb-2">
                    <i class="fa-solid fa-arrows-left-right text-amber-400 mr-2"></i> <span id="i18n-ctrl-heading">치수 제어 및 닮음비 조정</span>
                </h2>

                <!-- Large Pyramid Slider -->
                <div class="space-y-1">
                    <div class="flex justify-between text-xs">
                        <span class="text-amber-300 font-medium" id="i18n-label-large-base">큰 피라미드 밑변 ($a_1$)</span>
                        <span id="label-size-large" class="font-bold text-amber-400">35.4m</span>
                    </div>
                    <input type="range" id="input-size-large" min="10" max="60" step="0.1" value="35.4"
                        class="w-full accent-amber-400 bg-slate-800 rounded-lg cursor-pointer h-2" oninput="updateDimensions()">
                    <div class="flex justify-between text-[10px] text-slate-500">
                        <span>10m</span>
                        <span><span id="i18n-label-large-height">높이</span> $h_1 \approx$ <span id="label-height-large">21.6</span>m</span>
                        <span>60m</span>
                    </div>
                </div>

                <!-- Small Pyramid Slider -->
                <div class="space-y-1">
                    <div class="flex justify-between text-xs">
                        <span class="text-sky-300 font-medium" id="i18n-label-small-base">작은 피라미드 밑변 ($a_2$)</span>
                        <span id="label-size-small" class="font-bold text-sky-400">7.8m</span>
                    </div>
                    <input type="range" id="input-size-small" min="2" max="30" step="0.1" value="7.8"
                        class="w-full accent-sky-400 bg-slate-800 rounded-lg cursor-pointer h-2" oninput="updateDimensions()">
                    <div class="flex justify-between text-[10px] text-slate-500">
                        <span>2m</span>
                        <span><span id="i18n-label-small-height">높이</span> $h_2 \approx$ <span id="label-height-small">4.8</span>m</span>
                        <span>30m</span>
                    </div>
                </div>

                <!-- Scale Factor Direct Slider -->
                <div class="p-3 bg-slate-900/60 rounded-xl border border-slate-800 space-y-2">
                    <div class="flex justify-between items-center text-xs">
                        <span class="text-slate-300" id="i18n-label-scale-k">닮음비계수 ($k = a_1 / a_2$)</span>
                        <span id="label-scale-k" class="text-sm font-extrabold text-amber-400">4.54 : 1</span>
                    </div>
                    <p class="text-[11px] text-slate-400" id="i18n-label-angle-desc">피라미드의 밑면 경사각($\theta \approx 50.7^\circ$)은 일정하게 유지되며 닮음 조건이 성립합니다.</p>
                </div>
            </div>

            <!-- Mathematical Exploration Card -->
            <div class="glass-panel-gold rounded-2xl p-5 flex flex-col space-y-4 flex-grow">
                <h2 class="text-base font-bold text-amber-300 flex items-center border-b border-amber-500/20 pb-2">
                    <i class="fa-solid fa-calculator text-amber-400 mr-2"></i> <span id="i18n-math-heading">닮음비와 도량형 비교 분석</span>
                </h2>

                <div class="grid grid-cols-1 gap-3">
                    
                    <!-- 1. Length Ratio -->
                    <div class="p-3 bg-slate-900/80 rounded-xl border border-slate-700/80 flex flex-col justify-between">
                        <div class="flex justify-between items-start">
                            <div>
                                <span class="text-xs font-semibold text-slate-300" id="i18n-math-l-title">1. 길이의 비 (닮음비)</span>
                                <p class="text-[11px] text-slate-400" id="i18n-math-l-desc">밑변, 높이, 대각선, 모서리 길이의 비</p>
                            </div>
                            <span class="px-2 py-0.5 bg-amber-500/20 text-amber-300 text-xs font-mono rounded">m : n</span>
                        </div>
                        <div class="mt-2 pt-2 border-t border-slate-800 flex justify-between items-baseline">
                            <span id="math-length-formula" class="text-xs text-slate-300"></span>
                            <span id="math-length-val" class="text-base font-bold text-amber-400">4.54 : 1</span>
                        </div>
                    </div>

                    <!-- 2. Area Ratio -->
                    <div class="p-3 bg-slate-900/80 rounded-xl border border-slate-700/80 flex flex-col justify-between">
                        <div class="flex justify-between items-start">
                            <div>
                                <span class="text-xs font-semibold text-slate-300" id="i18n-math-a-title">2. 넓이의 비</span>
                                <p class="text-[11px] text-slate-400" id="i18n-math-a-desc">밑넓이 및 겉면 유리창 표면적의 비</p>
                            </div>
                            <span class="px-2 py-0.5 bg-emerald-500/20 text-emerald-300 text-xs font-mono rounded">m² : n²</span>
                        </div>
                        <div class="mt-2 pt-2 border-t border-slate-800 flex justify-between items-baseline">
                            <span id="math-area-formula" class="text-xs text-slate-300"></span>
                            <span id="math-area-val" class="text-base font-bold text-emerald-400">20.60 : 1</span>
                        </div>
                    </div>

                    <!-- 3. Volume Ratio -->
                    <div class="p-3 bg-slate-900/80 rounded-xl border border-slate-700/80 flex flex-col justify-between">
                        <div class="flex justify-between items-start">
                            <div>
                                <span class="text-xs font-semibold text-slate-300" id="i18n-math-v-title">3. 부피의 비</span>
                                <p class="text-[11px] text-slate-400" id="i18n-math-v-desc">피라미드 내부 용적(공간)의 비</p>
                            </div>
                            <span class="px-2 py-0.5 bg-purple-500/20 text-purple-300 text-xs font-mono rounded">m³ : n³</span>
                        </div>
                        <div class="mt-2 pt-2 border-t border-slate-800 flex justify-between items-baseline">
                            <span id="math-volume-formula" class="text-xs text-slate-300"></span>
                            <span id="math-volume-val" class="text-base font-bold text-purple-400">93.56 : 1</span>
                        </div>
                    </div>

                    <!-- 4. Angle Invariance -->
                    <div class="p-3 bg-slate-900/80 rounded-xl border border-slate-700/80 flex justify-between items-center">
                        <div>
                            <span class="text-xs font-semibold text-slate-300" id="i18n-math-ang-title">4. 각도의 보존성</span>
                            <p class="text-[11px] text-slate-400" id="i18n-math-ang-desc">닮음인 두 입체도형의 대응각은 항상 일정</p>
                        </div>
                        <div class="text-right">
                            <span id="math-angle-val" class="text-sm font-bold text-cyan-400">θ = 50.7°</span>
                            <span class="block text-[10px] text-emerald-400 font-semibold" id="i18n-math-match-tag"><i class="fa-solid fa-check-double"></i> 완전 일치</span>
                        </div>
                    </div>

                </div>
            </div>

        </section>
    </main>

    <!-- Quiz Modal -->
    <div id="quiz-modal" class="fixed inset-0 z-50 bg-slate-950/80 backdrop-blur-md hidden flex items-center justify-center p-4">
        <div class="glass-panel max-w-xl w-full rounded-2xl border border-slate-700 p-6 shadow-2xl relative max-h-[90vh] overflow-y-auto">
            <button onclick="closeQuizModal()" class="absolute top-4 right-4 text-slate-400 hover:text-white text-lg">
                <i class="fa-solid fa-xmark"></i>
            </button>
            
            <div class="flex items-center space-x-3 mb-4">
                <div class="p-2.5 bg-indigo-500/20 text-indigo-400 rounded-xl border border-indigo-500/30">
                    <i class="fa-solid fa-brain text-xl"></i>
                </div>
                <div>
                    <h3 class="text-lg font-bold text-white" id="i18n-quiz-modal-title">루브르 피라미드 닮음비 개념 확인 퀴즈</h3>
                    <p class="text-xs text-slate-400" id="i18n-quiz-modal-sub">실제 측정값과 수학적 원리를 적용해 맞춰보세요!</p>
                </div>
            </div>

            <div id="quiz-container" class="space-y-6 my-4">
                <!-- Dynamic Quiz Items generated via JS -->
            </div>

            <div class="flex justify-between items-center pt-4 border-t border-slate-800">
                <span id="quiz-score" class="text-xs font-semibold text-amber-400"></span>
                <button onclick="submitQuiz()" class="px-4 py-2 bg-indigo-600 hover:bg-indigo-500 text-white font-medium text-xs rounded-lg transition-all" id="i18n-quiz-submit">
                    채점 및 정답 확인
                </button>
            </div>
        </div>
    </div>

    <!-- Footer -->
    <footer class="glass-panel mt-6 py-3 px-4 border-t border-slate-800 text-center text-xs text-slate-500" id="i18n-footer">
        루브르 박물관 유리 피라미드(Grande Pyramide & Pyramide Inversée) 닮음 탐구 프로그램 | 중등/고등 수학 '도형의 닮음과 활용' 교육용
    </footer>

    <script>
        // Global Application State
        const state = {
            lang: 'ko', // 'ko' or 'fr'
            viewMode: '3d', // '3d' or '2d'
            showWireframe: false,
            showDimensions: true,
            sizeLarge: 35.4, // Louvre Main Pyramid Base Side (meters)
            heightLarge: 21.6, // Louvre Main Pyramid Height (meters)
            sizeSmall: 7.8,   // Louvre Small Pyramid Base Side (meters)
            heightSmall: 4.8,  // Louvre Small Pyramid Height (meters)
            angleRad: 0,
            angleDeg: 0,
            kRatio: 1
        };

        // Internationalization Dictionary (Korean & French)
        const i18nDict = {
            ko: {
                headerTitle: "루브르 박물관 피라미드 닮음비 탐구",
                headerSubtitle: "입체도형의 닮음, 길이·넓이·부피비의 관계 입체 탐구",
                btn3D: "3D 시각화",
                btn2D: "2D 단면 비교",
                btnQuiz: "개념 퀴즈",
                title3D: "3D 인터랙티브뷰",
                title2D: "2D 유사삼각형 단면 비교뷰",
                resetCam: "시점 초기화",
                wireframe: "와이어프레임",
                dimensions: "치수 표시",
                helpRotate: "회전: 마우스 드래그 / 확대: 스크롤",
                helpLocation: "파리 루브르 박물관 나폴레옹 광장",
                presetTitle: "프리셋 설정:",
                presetLouvre: "실제 루브르 비율 (1 : 0.22)",
                presetHalf: "1 : 2 절반 비율",
                presetThird: "1 : 3 비율",
                ctrlHeading: "치수 제어 및 닮음비 조정",
                largeBase: "큰 피라미드 밑변 ($a_1$)",
                smallBase: "작은 피라미드 밑변 ($a_2$)",
                height: "높이",
                scaleK: "닮음비계수 ($k = a_1 / a_2$)",
                angleDesc: "피라미드의 밑면 경사각($\\theta \\approx 50.7^\\circ$)은 일정하게 유지되며 닮음 조건이 성립합니다.",
                mathHeading: "닮음비와 도량형 비교 분석",
                mathLTitle: "1. 길이의 비 (닮음비)",
                mathLDesc: "밑변, 높이, 대각선, 모서리 길이의 비",
                mathATitle: "2. 넓이의 비",
                mathADesc: "밑넓이 및 겉면 유리창 표면적의 비",
                mathVTitle: "3. 부피의 비",
                mathVDesc: "피라미드 내부 용적(공간)의 비",
                mathAngTitle: "4. 각도의 보존성",
                mathAngDesc: "닮음인 두 입체도형의 대응각은 항상 일정",
                matchTag: "<i class=\"fa-solid fa-check-double\"></i> 완전 일치",
                quizModalTitle: "루브르 피라미드 닮음비 개념 확인 퀴즈",
                quizModalSub: "실제 측정값과 수학적 원리를 적용해 맞춰보세요!",
                quizSubmit: "채점 및 정답 확인",
                quizResultText: (correct, total) => `총 ${total}문제 중 ${correct}문제 맞춤!`,
                footer: "루브르 박물관 유리 피라미드(Grande Pyramide & Pyramide Inversée) 닮음 탐구 프로그램 | 중등/고등 수학 '도형의 닮음과 활용' 교육용",
                canvasLargeTri: "큰 피라미드",
                canvasSmallTri: "작은 피라미드",
                canvasSimNotation: (k) => `[AA 닮음 조건] ΔABC  ∼  ΔA'B'C'  (닮음비  k = ${k} : 1)`,
                correctMsg: "정답입니다!",
                incorrectMsg: "오답입니다.",
                questions: [
                    {
                        q: "1. 루브르 큰 피라미드와 작은 피라미드의 닮음비(길이의 비)가 2 : 1 일 때, 밑면 넓이의 비는 얼마일까요?",
                        options: ["2 : 1", "4 : 1", "8 : 1", "1 : 2"],
                        correct: 1,
                        explanation: "닮음비가 m : n 일 때, 넓이의 비는 m² : n² 입니다. 따라서 2² : 1² = 4 : 1 입니다."
                    },
                    {
                        q: "2. 닮음비가 3 : 1 인 두 피라미드의 부피의 비는 얼마일까요?",
                        options: ["3 : 1", "6 : 1", "9 : 1", "27 : 1"],
                        correct: 3,
                        explanation: "닮음비가 m : n 일 때, 부피의 비는 m³ : n³ 입니다. 따라서 3³ : 1³ = 27 : 1 입니다."
                    },
                    {
                        q: "3. 피라미드의 크기를 2배로 확대했을 때, 밑면과 측면이 이루는 경사각(θ)은 어떻게 변할까요?",
                        options: ["2배로 증가한다", "절반으로 감소한다", "변함없이 동일하다", "4배로 증가한다"],
                        correct: 2,
                        explanation: "서로 닮은 입체도형에서 대응하는 모든 각의 크기는 일정하게 유지(보존)됩니다."
                    }
                ]
            },
            fr: {
                headerTitle: "Similitude des Pyramides du Louvre",
                headerSubtitle: "Explorateur 3D : Ratios de longueur, d'aire et de volume",
                btn3D: "Visualisation 3D",
                btn2D: "Coupe 2D",
                btnQuiz: "Quiz 개념",
                title3D: "Vue 3D Interactive",
                title2D: "Vue en Coupe 2D (Triangles Semblables)",
                resetCam: "Réinitialiser Vue",
                wireframe: "Fil de fer",
                dimensions: "Dimensions",
                helpRotate: "Rotation : Glisser / Zoom : Molette",
                helpLocation: "Place Napoléon, Musée du Louvre, Paris",
                presetTitle: "Préréglages :",
                presetLouvre: "Ratio réel du Louvre (1 : 0.22)",
                presetHalf: "Ratio 1 : 2 (Moitié)",
                presetThird: "Ratio 1 : 3",
                ctrlHeading: "Dimensions & Rapport de Similitude",
                largeBase: "Base de la grande pyramide ($a_1$)",
                smallBase: "Base de la petite pyramide ($a_2$)",
                height: "Hauteur",
                scaleK: "Rapport de similitude ($k = a_1 / a_2$)",
                angleDesc: "L'angle d'inclinaison (\\(\\theta \\approx 50.7^\\circ\\)) reste invariant (Condition de similitude).",
                mathHeading: "Analyse Comparative des Ratios",
                mathLTitle: "1. Ratio de Longueur (Similitude)",
                mathLDesc: "Ratio des bases, hauteurs, diagonales et arêtes",
                mathATitle: "2. Ratio d'Aire",
                mathADesc: "Ratio de la surface de base et des vitraux",
                mathVTitle: "3. Ratio de Volume",
                mathVDesc: "Ratio de la capacité (volume intérieur)",
                mathAngTitle: "4. Invariance des Angles",
                mathAngDesc: "Les angles correspondants des solides semblables sont invariants",
                matchTag: "<i class=\"fa-solid fa-check-double\"></i> Identique",
                quizModalTitle: "Quiz sur la Similitude des Pyramides du Louvre",
                quizModalSub: "Appliquez vos connaissances géométriques et vérifiez vos réponses !",
                quizSubmit: "Corriger & Voir Réponses",
                quizResultText: (correct, total) => `${correct} réponse(s) correcte(s) sur ${total} !`,
                footer: "Explorateur de similitude des pyramides en verre du Louvre (Grande Pyramide & Pyramide Inversée) | Outil pédagogique de géométrie",
                canvasLargeTri: "Grande Pyramide",
                canvasSmallTri: "Petite Pyramide",
                canvasSimNotation: (k) => `[Condition AA] ΔABC  ∼  ΔA'B'C'  (Rapport k = ${k} : 1)`,
                correctMsg: "Correct !",
                incorrectMsg: "Incorrect.",
                questions: [
                    {
                        q: "1. Si le rapport de similitude (longueur) entre la grande et la petite pyramide du Louvre est de 2 : 1, quel est le ratio de leur surface de base ?",
                        options: ["2 : 1", "4 : 1", "8 : 1", "1 : 2"],
                        correct: 1,
                        explanation: "Si le rapport de similitude est m : n, le ratio des aires est m² : n². Ainsi, 2² : 1² = 4 : 1."
                    },
                    {
                        q: "2. Si le rapport de similitude entre deux pyramides est de 3 : 1, quel est le ratio de leur volume ?",
                        options: ["3 : 1", "6 : 1", "9 : 1", "27 : 1"],
                        correct: 3,
                        explanation: "Si le rapport de similitude est m : n, le ratio des volumes est m³ : n³. Ainsi, 3³ : 1³ = 27 : 1."
                    },
                    {
                        q: "3. Lorsque la taille d'une pyramide est doublée, comment varie l'angle d'inclinaison (θ) des faces ?",
                        options: ["Il double", "Il diminue de moitié", "Il reste invariant", "Il quadruple"],
                        correct: 2,
                        explanation: "Pour deux solides semblables, tous les angles correspondants restent rigoureusement identiques (invariance)."
                    }
                ]
            }
        };

        // Three.js References
        let scene, camera, renderer, controls;
        let largePyramidMesh, smallPyramidMesh;
        let largeWireframe, smallWireframe;
        let largeGroup, smallGroup;
        let dimensionsGroup;

        // Initialize App on DOM Load
        window.addEventListener('DOMContentLoaded', () => {
            initMathEngine();
            initThreeJS();
            initCanvas2D();
            setLanguage('ko'); // Default to Korean
            updateDimensions();
            
            // Resize handling
            window.addEventListener('resize', onWindowResize);
        });

        // Set Language (ko / fr)
        function setLanguage(lang) {
            state.lang = lang;
            const t = i18nDict[lang];

            // Update Language Switcher Buttons Style
            const btnKo = document.getElementById('btn-lang-ko');
            const btnFr = document.getElementById('btn-lang-fr');
            if (lang === 'ko') {
                btnKo.className = "px-2.5 py-1 rounded-md text-xs font-semibold bg-amber-500 text-slate-950 transition-all";
                btnFr.className = "px-2.5 py-1 rounded-md text-xs font-semibold text-slate-300 hover:text-white transition-all";
            } else {
                btnFr.className = "px-2.5 py-1 rounded-md text-xs font-semibold bg-amber-500 text-slate-950 transition-all";
                btnKo.className = "px-2.5 py-1 rounded-md text-xs font-semibold text-slate-300 hover:text-white transition-all";
            }

            // Update UI Texts
            document.getElementById('i18n-header-title').innerText = t.headerTitle;
            document.getElementById('i18n-header-subtitle').innerText = t.headerSubtitle;
            document.getElementById('i18n-btn-3d').innerText = t.btn3D;
            document.getElementById('i18n-btn-2d').innerText = t.btn2D;
            document.getElementById('i18n-btn-quiz').innerText = t.btnQuiz;

            document.getElementById('current-view-title').innerText = state.viewMode === '3d' ? t.title3D : t.title2D;
            document.getElementById('i18n-btn-reset').innerText = t.resetCam;
            document.getElementById('i18n-btn-wireframe').innerText = t.wireframe;
            document.getElementById('i18n-btn-dimensions').innerText = t.dimensions;

            document.getElementById('i18n-help-rotate').innerText = t.helpRotate;
            document.getElementById('i18n-help-location').innerText = t.helpLocation;

            document.getElementById('i18n-preset-title').innerText = t.presetTitle;
            document.getElementById('i18n-preset-louvre').innerText = t.presetLouvre;
            document.getElementById('i18n-preset-half').innerText = t.presetHalf;
            document.getElementById('i18n-preset-third').innerText = t.presetThird;

            document.getElementById('i18n-ctrl-heading').innerText = t.ctrlHeading;
            document.getElementById('i18n-label-large-base').innerHTML = t.largeBase;
            document.getElementById('i18n-label-small-base').innerHTML = t.smallBase;
            document.getElementById('i18n-label-large-height').innerText = t.height;
            document.getElementById('i18n-label-small-height').innerText = t.height;
            document.getElementById('i18n-label-scale-k').innerHTML = t.scaleK;
            document.getElementById('i18n-label-angle-desc').innerHTML = t.angleDesc;

            document.getElementById('i18n-math-heading').innerText = t.mathHeading;
            document.getElementById('i18n-math-l-title').innerText = t.mathLTitle;
            document.getElementById('i18n-math-l-desc').innerText = t.mathLDesc;
            document.getElementById('i18n-math-a-title').innerText = t.mathATitle;
            document.getElementById('i18n-math-a-desc').innerText = t.mathADesc;
            document.getElementById('i18n-math-v-title').innerText = t.mathVTitle;
            document.getElementById('i18n-math-v-desc').innerText = t.mathVDesc;
            document.getElementById('i18n-math-ang-title').innerText = t.mathAngTitle;
            document.getElementById('i18n-math-ang-desc').innerText = t.mathAngDesc;
            document.getElementById('i18n-math-match-tag').innerHTML = t.matchTag;

            document.getElementById('i18n-quiz-modal-title').innerText = t.quizModalTitle;
            document.getElementById('i18n-quiz-modal-sub').innerText = t.quizModalSub;
            document.getElementById('i18n-quiz-submit').innerText = t.quizSubmit;

            document.getElementById('i18n-footer').innerText = t.footer;

            setupQuiz();
            updateDimensions();
        }

        // Calculate and sync derived measurements
        function updateDimensions() {
            const sizeL = parseFloat(document.getElementById('input-size-large').value);
            const sizeS = parseFloat(document.getElementById('input-size-small').value);

            state.sizeLarge = sizeL;
            state.sizeSmall = sizeS;

            // Maintain constant inclination angle θ (Louvre Pyramid angle ≈ 50.7 degrees)
            const tanTheta = 21.64 / (35.42 / 2); // ~1.2219
            state.angleRad = Math.atan(tanTheta);
            state.angleDeg = (state.angleRad * 180 / Math.PI);

            state.heightLarge = (state.sizeLarge / 2) * tanTheta;
            state.heightSmall = (state.sizeSmall / 2) * tanTheta;

            state.kRatio = state.sizeLarge / state.sizeSmall;

            // Update UI Labels
            document.getElementById('label-size-large').innerText = `${state.sizeLarge.toFixed(1)}m`;
            document.getElementById('label-height-large').innerText = `${state.heightLarge.toFixed(1)}`;
            document.getElementById('label-size-small').innerText = `${state.sizeSmall.toFixed(1)}m`;
            document.getElementById('label-height-small').innerText = `${state.heightSmall.toFixed(1)}`;
            document.getElementById('label-scale-k').innerText = `${state.kRatio.toFixed(2)} : 1`;

            // Update Math Display Cards
            renderMathFormulas();

            // Re-render 3D / 2D Visuals
            if (state.viewMode === '3d') {
                update3DModels();
            } else {
                draw2DCrossSection();
            }
        }

<!-- ... existing code ... -->
        // Switch View Modes (3D vs 2D)
        function switchView(mode) {
            state.viewMode = mode;
            const v3d = document.getElementById('viewport-3d');
            const v2d = document.getElementById('viewport-2d');
            const btn3d = document.getElementById('btn-mode-3d');
            const btn2d = document.getElementById('btn-mode-2d');
            const title = document.getElementById('current-view-title');
            const t = i18nDict[state.lang];

            if (mode === '3d') {
                v3d.classList.remove('hidden');
                v2d.classList.add('hidden');
                btn3d.className = "px-3 py-1.5 rounded-md bg-amber-500 text-slate-950 font-medium hover:bg-amber-400 transition-all shadow-sm";
                btn2d.className = "px-3 py-1.5 rounded-md bg-slate-800 text-slate-300 hover:bg-slate-700 transition-all border border-slate-700";
                title.innerText = t.title3D;
                onWindowResize();
            } else {
                v3d.classList.add('hidden');
                v2d.classList.remove('hidden');
                btn2d.className = "px-3 py-1.5 rounded-md bg-amber-500 text-slate-950 font-medium hover:bg-amber-400 transition-all shadow-sm";
                btn3d.className = "px-3 py-1.5 rounded-md bg-slate-800 text-slate-300 hover:bg-slate-700 transition-all border border-slate-700";
                title.innerText = t.title2D;
                setTimeout(draw2DCrossSection, 50);
            }
        }
<!-- ... existing code ... -->
        // Draw 2D Similar Triangle Overlay
        function draw2DCrossSection() {
            const canvas = document.getElementById('canvas-2d');
            if (!canvas) return;
            const ctx = canvas.getContext('2d');
            const w = canvas.width;
            const h = canvas.height;
            const t = i18nDict[state.lang];

            ctx.clearRect(0, 0, w, h);

            // Background grid
            ctx.strokeStyle = 'rgba(51, 65, 85, 0.4)';
            ctx.lineWidth = 1;
            const gridSize = 30;
            for(let x=0; x<w; x+=gridSize) {
                ctx.beginPath(); ctx.moveTo(x, 0); ctx.lineTo(x, h); ctx.stroke();
            }
            for(let y=0; y<h; y+=gridSize) {
                ctx.beginPath(); ctx.moveTo(0, y); ctx.lineTo(w, y); ctx.stroke();
            }

            // Draw Ground Baseline
            const groundY = h - 60;
            ctx.strokeStyle = '#64748b';
            ctx.lineWidth = 2;
            ctx.beginPath();
            ctx.moveTo(20, groundY);
            ctx.lineTo(w - 20, groundY);
            ctx.stroke();

            // Scale calculations for fitting triangles side-by-side
            const maxRealSize = Math.max(state.sizeLarge, state.sizeSmall) * 1.5;
            const pxPerMeter = (w * 0.38) / maxRealSize;

            // --- Draw Large Pyramid Cross Section (ΔABC) ---
            const centerL_X = w * 0.3;
            const baseL_px = state.sizeLarge * pxPerMeter;
            const heightL_px = state.heightLarge * pxPerMeter;

            const A = { x: centerL_X, y: groundY - heightL_px };
            const B = { x: centerL_X - baseL_px/2, y: groundY };
            const C = { x: centerL_X + baseL_px/2, y: groundY };

            // Fill Triangle
            ctx.fillStyle = 'rgba(245, 158, 11, 0.15)';
            ctx.beginPath();
            ctx.moveTo(B.x, B.y);
            ctx.lineTo(A.x, A.y);
            ctx.lineTo(C.x, C.y);
            ctx.closePath();
            ctx.fill();

            // Stroke Triangle
            ctx.strokeStyle = '#f59e0b';
            ctx.lineWidth = 3;
            ctx.stroke();

            // Height line
            ctx.setLineDash([4, 4]);
            ctx.strokeStyle = '#fbbf24';
            ctx.beginPath();
            ctx.moveTo(A.x, A.y);
            ctx.lineTo(centerL_X, groundY);
            ctx.stroke();
            ctx.setLineDash([]);

            // Labels
            ctx.fillStyle = '#fde68a';
            ctx.font = 'bold 13px Noto Sans KR, sans-serif';
            ctx.fillText(`${t.canvasLargeTri} (ΔABC)`, centerL_X - 50, A.y - 15);
            ctx.fillText(`a₁ = ${state.sizeLarge.toFixed(1)}m`, centerL_X - 25, groundY + 25);
            ctx.fillText(`h₁ = ${state.heightLarge.toFixed(1)}m`, centerL_X + 8, groundY - heightL_px/2);

            // Angle indicator θ1
            drawAngleArc(ctx, B.x, B.y, 25, 0, -state.angleRad, '#f59e0b', `θ = ${state.angleDeg.toFixed(1)}°`);

            // --- Draw Small Pyramid Cross Section (ΔA'B'C') ---
            const centerS_X = w * 0.75;
            const baseS_px = state.sizeSmall * pxPerMeter;
            const heightS_px = state.heightSmall * pxPerMeter;

            const A2 = { x: centerS_X, y: groundY - heightS_px };
            const B2 = { x: centerS_X - baseS_px/2, y: groundY };
            const C2 = { x: centerS_X + baseS_px/2, y: groundY };

            // Fill Triangle
            ctx.fillStyle = 'rgba(56, 189, 248, 0.2)';
            ctx.beginPath();
            ctx.moveTo(B2.x, B2.y);
            ctx.lineTo(A2.x, A2.y);
            ctx.lineTo(C2.x, C2.y);
            ctx.closePath();
            ctx.fill();

            // Stroke Triangle
            ctx.strokeStyle = '#38bdf8';
            ctx.lineWidth = 3;
            ctx.stroke();

            // Height line
            ctx.setLineDash([4, 4]);
            ctx.strokeStyle = '#7dd3fc';
            ctx.beginPath();
            ctx.moveTo(A2.x, A2.y);
            ctx.lineTo(centerS_X, groundY);
            ctx.stroke();
            ctx.setLineDash([]);

            // Labels
            ctx.fillStyle = '#bae6fd';
            ctx.fillText(`${t.canvasSmallTri} (ΔA'B'C')`, centerS_X - 55, A2.y - 15);
            ctx.fillText(`a₂ = ${state.sizeSmall.toFixed(1)}m`, centerS_X - 25, groundY + 25);
            ctx.fillText(`h₂ = ${state.heightSmall.toFixed(1)}m`, centerS_X + 8, groundY - heightS_px/2);

            // Angle indicator θ2
            drawAngleArc(ctx, B2.x, B2.y, 20, 0, -state.angleRad, '#38bdf8', `θ = ${state.angleDeg.toFixed(1)}°`);

            // Similarity Notation ΔABC ~ ΔA'B'C'
            ctx.fillStyle = '#e2e8f0';
            ctx.font = 'bold 14px Noto Sans KR, sans-serif';
            ctx.fillText(t.canvasSimNotation(state.kRatio.toFixed(2)), w * 0.2, 35);
        }

        // Interactive Quiz Logic
        function setupQuiz() {
            const container = document.getElementById('quiz-container');
            if (!container) return;
            container.innerHTML = '';

            const t = i18nDict[state.lang];
            const questions = t.questions;

            questions.forEach((item, qIdx) => {
                const qDiv = document.createElement('div');
                qDiv.className = "p-4 bg-slate-900/90 rounded-xl border border-slate-800 space-y-3";
                
                let optionsHTML = item.options.map((opt, oIdx) => `
                    <label class="flex items-center space-x-2 text-xs text-slate-300 p-2 rounded-lg bg-slate-800/60 hover:bg-slate-800 cursor-pointer transition-all">
                        <input type="radio" name="quiz-${qIdx}" value="${oIdx}" class="accent-indigo-500">
                        <span>${opt}</span>
                    </label>
                `).join('');

                qDiv.innerHTML = `
                    <p class="text-xs md:text-sm font-semibold text-slate-100">${item.q}</p>
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-2">${optionsHTML}</div>
                    <div id="quiz-feedback-${qIdx}" class="hidden text-xs p-2.5 rounded-lg"></div>
                `;
                container.appendChild(qDiv);
            });
            document.getElementById('quiz-score').innerText = '';
        }

        function openQuizModal() {
            document.getElementById('quiz-modal').classList.remove('hidden');
        }

        function closeQuizModal() {
            document.getElementById('quiz-modal').classList.add('hidden');
        }

        function submitQuiz() {
            let score = 0;
            const t = i18nDict[state.lang];
            const questions = t.questions;

            questions.forEach((item, qIdx) => {
                const selected = document.querySelector(`input[name="quiz-${qIdx}"]:checked`);
                const feedbackEl = document.getElementById(`quiz-feedback-${qIdx}`);
                feedbackEl.classList.remove('hidden');

                if (selected && parseInt(selected.value) === item.correct) {
                    score++;
                    feedbackEl.className = "text-xs p-2.5 rounded-lg bg-emerald-500/20 text-emerald-300 border border-emerald-500/30";
                    feedbackEl.innerHTML = `<i class="fa-solid fa-circle-check mr-1"></i> <strong>${t.correctMsg}</strong> ${item.explanation}`;
                } else {
                    feedbackEl.className = "text-xs p-2.5 rounded-lg bg-rose-500/20 text-rose-300 border border-rose-500/30";
                    feedbackEl.innerHTML = `<i class="fa-solid fa-circle-xmark mr-1"></i> <strong>${t.incorrectMsg}</strong> ${item.explanation}`;
                }
            });

            document.getElementById('quiz-score').innerText = t.quizResultText(score, questions.length);
        }
    </script>
</body>
</html>
