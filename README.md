# makemoneybox
健康餐賺錢店遊戲


<!DOCTYPE html>
<html lang="zh-Hant">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>健康餐賺錢店 🍱 - 寫實像素配料版</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- FontAwesome for Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=ZCOOL+KuaiLe&family=Noto+Sans+TC:wght@400;700;900&display=swap');
        
        body {
            font-family: 'Noto Sans TC', sans-serif;
            background-color: #f7e1d7; /* Warm, cozy pastel pinkish-beige matching "Good Pizza" */
            color: #4a3728;
            user-select: none;
            -webkit-user-select: none;
        }

        /* Pixel art cozy theme styles */
        .pixel-cardboard {
            background-color: #eddcd2;
            border: 4px solid #4a3728;
            box-shadow: 4px 4px 0px 0px #4a3728;
        }

        .pixel-bin-container {
            background-color: #dfc7c1;
            border: 3px solid #5c4033;
            box-shadow: inset 0px 4px 0px rgba(0,0,0,0.15);
        }

        .pixel-btn-cozy {
            background-color: #fca5a5;
            color: #4a3728;
            border: 3px solid #4a3728;
            box-shadow: 2px 2px 0px 0px #4a3728;
            transition: all 0.05s ease;
        }

        .pixel-btn-cozy:active {
            transform: translate(2px, 2px);
            box-shadow: 0px 0px 0px 0px #4a3728;
        }

        .pixel-text {
            text-shadow: 2px 2px 0px #1f2937, -2px -2px 0px #1f2937, 2px -2px 0px #1f2937, -2px 2px 0px #1f2937, 3px 3px 0px #000;
        }

        /* Food item general styling - borderless, pixel shadow */
        .bento-item {
            touch-action: none;
            cursor: grab;
            transition: filter 0.1s, transform 0.05s;
            background: transparent !important;
            filter: drop-shadow(2px 3px 0px rgba(0,0,0,0.3));
        }
        .bento-item:active {
            cursor: grabbing;
        }

        .bento-item.dragging {
            filter: drop-shadow(4px 10px 4px rgba(0,0,0,0.4)) scale(1.1);
            z-index: 100;
        }

        /* Pulsing overlap highlight for realistic warnings */
        .item-overlap {
            filter: drop-shadow(0 0 6px #ef4444) drop-shadow(2px 3px 0px rgba(0,0,0,0.3));
            animation: pulse-red-pixel 0.6s infinite alternate;
        }

        @keyframes pulse-red-pixel {
            0% { transform: scale(1) rotate(var(--item-rot, 0deg)); }
            100% { transform: scale(1.06) rotate(var(--item-rot, 0deg)); }
        }

        /* 浮空並淡出的出餐加錢動畫樣式 */
        @keyframes bento-fade-up-out {
            0% { transform: translate(-50%, -30%) scale(0.6); opacity: 0; }
            15% { transform: translate(-50%, -50%) scale(1.15); opacity: 1; }
            30% { transform: translate(-50%, -50%) scale(1); opacity: 1; }
            100% { transform: translate(-50%, -100%) scale(0.85); opacity: 0; }
        }
        .animate-splash {
            animation: bento-fade-up-out 1.2s cubic-bezier(0.18, 0.89, 0.32, 1.28) forwards;
        }
    </style>
</head>
<body class="overflow-x-hidden min-h-screen flex flex-col justify-between">

    <!-- SOUND MANAGER (Web Audio API) -->
    <script>
        const SoundFX = {
            ctx: null,
            init() {
                if (!this.ctx) {
                    this.ctx = new (window.AudioContext || window.webkitAudioContext)();
                }
            },
            play(type) {
                this.init();
                if (!this.ctx) return;
                
                if (this.ctx.state === 'suspended') {
                    this.ctx.resume();
                }

                switch (type) {
                    case 'spawn': // Grab food from bin
                        this.beep(550, 0.08, 'triangle', 0.12);
                        break;
                    case 'drag': // Picking up
                        this.beep(460, 0.04, 'triangle', 0.08);
                        break;
                    case 'drop': // Drop onto bento / Snap
                        this.beep(380, 0.08, 'sine', 0.15);
                        break;
                    case 'perfect': // Perfect plating served
                        this.melody([523.25, 659.25, 783.99, 1046.50], [0.1, 0.1, 0.1, 0.25]); 
                        break;
                    case 'normal': // Standard success
                        this.melody([523.25, 783.99], [0.15, 0.2]); 
                        break;
                    case 'fail': // Error buzzer
                        this.buzzer();
                        break;
                    case 'warn': // Overlap warning
                        this.beep(160, 0.12, 'sawtooth', 0.06);
                        break;
                    case 'trash': // Delete item / Trash
                        this.beep(180, 0.15, 'noise', 0.1);
                        break;
                }
            },
            beep(freq, duration, type = 'sine', vol = 0.1) {
                if (type === 'noise') {
                    this.playNoise(duration, vol);
                    return;
                }
                const osc = this.ctx.createOscillator();
                const gain = this.ctx.createGain();
                osc.type = type;
                osc.frequency.setValueAtTime(freq, this.ctx.currentTime);
                gain.gain.setValueAtTime(vol, this.ctx.currentTime);
                gain.gain.exponentialRampToValueAtTime(0.01, this.ctx.currentTime + duration);
                osc.connect(gain);
                gain.connect(this.ctx.destination);
                osc.start();
                osc.stop(this.ctx.currentTime + duration);
            },
            playNoise(duration, vol) {
                const bufferSize = this.ctx.sampleRate * duration;
                const buffer = this.ctx.createBuffer(1, bufferSize, this.ctx.sampleRate);
                const data = buffer.getChannelData(0);
                for (let i = 0; i < bufferSize; i++) {
                    data[i] = Math.random() * 2 - 1;
                }
                const noise = this.ctx.createBufferSource();
                noise.buffer = buffer;
                const filter = this.ctx.createBiquadFilter();
                filter.type = 'lowpass';
                filter.frequency.setValueAtTime(400, this.ctx.currentTime);
                const gain = this.ctx.createGain();
                gain.gain.setValueAtTime(vol, this.ctx.currentTime);
                gain.gain.exponentialRampToValueAtTime(0.01, this.ctx.currentTime + duration);
                noise.connect(filter);
                filter.connect(gain);
                gain.connect(this.ctx.destination);
                noise.start();
            },
            melody(freqs, durations) {
                let time = this.ctx.currentTime;
                freqs.forEach((freq, idx) => {
                    const osc = this.ctx.createOscillator();
                    const gain = this.ctx.createGain();
                    osc.type = 'sine';
                    osc.frequency.setValueAtTime(freq, time);
                    gain.gain.setValueAtTime(0.12, time);
                    gain.gain.exponentialRampToValueAtTime(0.01, time + durations[idx]);
                    osc.connect(gain);
                    gain.connect(this.ctx.destination);
                    osc.start(time);
                    osc.stop(time + durations[idx]);
                    time += durations[idx] * 0.85;
                });
            },
            buzzer() {
                const osc = this.ctx.createOscillator();
                const gain = this.ctx.createGain();
                osc.type = 'sawtooth';
                osc.frequency.setValueAtTime(100, this.ctx.currentTime);
                osc.frequency.linearRampToValueAtTime(50, this.ctx.currentTime + 0.35);
                gain.gain.setValueAtTime(0.15, this.ctx.currentTime);
                gain.gain.linearRampToValueAtTime(0.01, this.ctx.currentTime + 0.35);
                osc.connect(gain);
                gain.connect(this.ctx.destination);
                osc.start();
                osc.stop(this.ctx.currentTime + 0.35);
            }
        };
    </script>

    <!-- MAIN CONTAINER -->
    <div id="game-container" class="w-full max-w-6xl mx-auto p-2 sm:p-4 flex-grow flex flex-col justify-between">
        
        <!-- TOP HUD (GOOD PIZZA HUD STYLE) -->
        <header class="flex justify-between items-center bg-[#ffebeb] border-4 border-[#4a3728] rounded-xl p-2.5 shadow-sm">
            <div class="flex items-center gap-4">
                <span class="text-2xl">🍱</span>
                <div>
                    <h1 id="game-level-title" class="text-md sm:text-lg font-black text-[#4a3728]">健康餐賺錢店</h1>
                    <p class="text-3xs text-[#7c6356] font-bold">披薩大亨式手感 ‧ 圓形健康擺盤</p>
                </div>
            </div>

            <div class="flex items-center gap-3 sm:gap-6 text-xs sm:text-sm font-black text-[#4a3728]">
                <div class="bg-[#f0d1c8] px-2.5 py-1 rounded border-2 border-[#4a3728]">
                    ⏱️ <span id="game-timer">150s</span>
                </div>
                <div class="bg-[#e2f0c8] px-2.5 py-1 rounded border-2 border-[#4a3728] text-green-800">
                    💰 <span id="game-revenue">$0</span>
                </div>
                <div class="bg-[#d1e8ff] px-2.5 py-1 rounded border-2 border-[#4a3728] text-blue-800">
                    🎯 <span id="game-target">$100</span>
                </div>
            </div>
            
            <div class="flex items-center gap-2">
                <button onclick="toggleGuide()" class="pixel-btn-cozy font-bold px-2 py-1 rounded text-2xs">
                    <i class="fa-solid fa-book-open mr-1"></i>企劃指南
                </button>
                <button onclick="toggleMusic()" id="btn-sound" class="pixel-btn-cozy font-bold p-1 rounded w-8 text-center text-xs">
                    <i class="fa-solid fa-volume-high"></i>
                </button>
            </div>
        </header>

        <!-- START SCREEN -->
        <div id="screen-start" class="flex-grow flex flex-col justify-center items-center py-8 px-4 text-center">
            <div class="mb-6 relative">
                <!-- Bento Showcase matching Good Pizza Art -->
                <div class="w-44 h-44 sm:w-52 sm:h-52 bg-[#dfc7c1] rounded-full border-8 border-[#5c4033] p-2 flex items-center justify-center shadow-2xl mx-auto">
                    <div class="relative w-full h-full rounded-full bg-[#fcf5eb] overflow-hidden flex items-center justify-center border-4 border-[#dfc7c1]">
                        <!-- Purple Rice Dome in center -->
                        <div class="w-20 h-24 rounded-full bg-[#401f3e] border-4 border-[#5c2b59] shadow-md flex items-center justify-center text-3xs font-black text-pink-200">紫米飯</div>
                        <span class="absolute top-4 text-xl animate-bounce">🥦</span>
                        <span class="absolute right-4 text-xl animate-bounce" style="animation-delay: 0.2s">🍠</span>
                        <span class="absolute bottom-4 text-xl animate-bounce" style="animation-delay: 0.4s">🥚</span>
                        <span class="absolute left-4 text-xl animate-bounce" style="animation-delay: 0.6s">🥬</span>
                    </div>
                </div>
                <div class="absolute top-2 -right-6 bg-red-500 text-white text-xs font-bold px-3 py-1 rounded-full rotate-12 border-2 border-white">
                    披薩式拖拽！
                </div>
            </div>
            
            <h2 class="text-4xl sm:text-6xl font-extrabold text-[#4a3728] mb-2 pixel-text">健康餐賺錢店</h2>
            <p class="text-xs sm:text-sm text-[#7c5d49] max-w-lg mb-8 font-bold leading-relaxed">
                經典《可口的披薩》玩法升級！<br>
                從上方的<b>配料格中直接抓取寫實像素食材</b>放入下方的圓盒。<br>
                將 1 樣主菜與 7 樣配菜完美環狀排列，創造不重疊的紫米便當藝術！
            </p>

            <div class="flex flex-col gap-3 w-full max-w-xs">
                <button onclick="showLevelSelector()" class="pixel-btn-cozy bg-[#86efac] hover:bg-green-400 font-black text-xl py-3.5 px-6 rounded-xl tracking-wider">
                    開始配膳 🍳
                </button>
                <button onclick="toggleGuide()" class="pixel-btn-cozy bg-[#dfc7c1] hover:bg-slate-300 font-bold py-2 px-6 rounded-lg text-sm">
                    查看關卡與顧客對話
                </button>
            </div>
        </div>

        <!-- LEVEL SELECTOR SCREEN (Reduced to 3 Levels for simplicity) -->
        <div id="screen-levels" class="hidden flex-grow flex flex-col justify-center py-4 px-2">
            <h3 class="text-xl font-black text-center text-[#4a3728] mb-6"><i class="fa-solid fa-store mr-1"></i>選擇今日營業關卡</h3>
            
            <div class="grid grid-cols-1 md:grid-cols-3 gap-6 max-w-3xl mx-auto w-full">
                <!-- Level 1 (Only 1 bento needed!) -->
                <div class="bg-[#eddcd2] p-5 rounded-xl border-4 border-[#4a3728] flex flex-col justify-between hover:bg-[#e6ccb2] cursor-pointer transition" onclick="startLevel(1)">
                    <div>
                        <div class="text-green-700 font-bold text-xs">DAY 01</div>
                        <h4 class="text-md font-black text-gray-800 mb-2">新手紫米店 (試玩)</h4>
                        <p class="text-xs text-gray-600 mb-4">客群：溫和的新手<br>點單：雞胸肉+正常飯<br>目標：做出 <b class="text-green-700 text-sm">1</b> 份便當 ($100)<br>時限：延長至 <b class="text-blue-700">150秒</b></p>
                    </div>
                    <button class="pixel-btn-cozy bg-[#86efac] text-xs font-bold py-1.5 w-full rounded">開業</button>
                </div>
                
                <!-- Level 2 -->
                <div class="bg-[#eddcd2] p-5 rounded-xl border-4 border-[#4a3728] flex flex-col justify-between hover:bg-[#e6ccb2] cursor-pointer transition" onclick="startLevel(2)">
                    <div>
                        <div class="text-blue-700 font-bold text-xs">DAY 02</div>
                        <h4 class="text-md font-black text-gray-800 mb-2">少油半飯計畫</h4>
                        <p class="text-xs text-gray-600 mb-4">客群：健康上班族<br>點單：解鎖豬排、半飯<br>目標：做出 <b class="text-blue-700 text-sm">2</b> 份便當 ($200)<br>時限：延長至 <b class="text-blue-700">180秒</b></p>
                    </div>
                    <button class="pixel-btn-cozy bg-[#93c5fd] text-xs font-bold py-1.5 w-full rounded">開業</button>
                </div>

                <!-- Level 3 -->
                <div class="bg-[#eddcd2] p-5 rounded-xl border-4 border-[#4a3728] flex flex-col justify-between hover:bg-[#e6ccb2] cursor-pointer transition" onclick="startLevel(3)">
                    <div>
                        <div class="text-orange-700 font-bold text-xs">DAY 03</div>
                        <h4 class="text-md font-black text-gray-800 mb-2">教練重磅增肌</h4>
                        <p class="text-xs text-gray-600 mb-4">客群：傑克教練<br>點單：解鎖牛五花、不飯<br>目標：做出 <b class="text-orange-700 text-sm">3</b> 份便當 ($300)<br>時限：延長至 <b class="text-blue-700">180秒</b></p>
                    </div>
                    <button class="pixel-btn-cozy bg-[#fdba74] text-xs font-bold py-1.5 w-full rounded">開業</button>
                </div>
            </div>

            <button onclick="showStartScreen()" class="mt-8 mx-auto pixel-btn-cozy bg-[#dfc7c1] font-bold px-6 py-2 rounded-lg max-w-xs text-xs">
                返回主畫面
            </button>
        </div>

        <!-- PLAYING GAME SCREEN -->
        <div id="screen-game" class="hidden flex-grow flex flex-col gap-2">
            
            <!-- TOP SECTION: CUSTOMER DIALOGUE & HUD (Compact "Good Pizza" counter style) -->
            <div class="grid grid-cols-1 md:grid-cols-12 gap-2 bg-[#fbe8e1] p-2 rounded-xl border-4 border-[#4a3728] items-center">
                <!-- Customer Avatar (Left 2 cols) -->
                <div class="md:col-span-2 flex flex-col items-center justify-center border-r-2 border-[#e6ccb2] pr-2">
                    <div class="relative bg-white border-2 border-[#4a3728] rounded-lg p-1 w-14 h-14 flex items-center justify-center shadow-inner">
                        <div id="cust-patience-bar" class="absolute left-0 bottom-0 top-0 bg-red-400 opacity-20 transition-all" style="width: 100%;"></div>
                        <div id="cust-avatar" class="w-12 h-12"></div>
                    </div>
                    <span id="cust-name" class="text-3xs font-black bg-[#dfc7c1] px-1.5 py-0.5 rounded mt-1 border border-[#4a3728]">顧客</span>
                    <!-- 心情與耐性狀態文字標籤 -->
                    <span id="cust-patience-txt" class="text-[9px] font-black text-green-600 mt-1">耐性十足</span>
                </div>

                <!-- Customer Speech Bubble (Center 7 cols) -->
                <div class="md:col-span-7 px-3 text-xs font-bold text-[#4a3728] leading-tight">
                    <div class="bg-white rounded-lg p-2 border-2 border-[#4a3728] relative min-h-[50px] flex items-center shadow-sm">
                        <div class="absolute left-[-6px] top-1/2 transform -translate-y-1/2 w-3 h-3 bg-white border-b-2 border-l-2 border-[#4a3728] rotate-45"></div>
                        <p id="cust-bubble" class="relative z-10 pl-1">哈囉！給我一份正常的紫米便當，記得放上雞胸肉，擺盤要漂亮喔！</p>
                    </div>
                </div>

                <!-- Plating Status / Tip Bar (Right 3 cols) -->
                <div class="md:col-span-3 flex flex-col gap-1.5 text-center bg-[#eddcd2] p-2 rounded-lg border-2 border-[#4a3728]">
                    <div id="plating-status" class="text-3xs font-black text-green-800 bg-[#e2f0c8] py-1 px-1.5 rounded border border-[#4a3728] shadow-sm">
                        ✨ 擺盤完美度：0%
                    </div>
                    <!-- 頂部精簡控制按鈕 -->
                    <div class="grid grid-cols-2 gap-1 text-3xs font-bold">
                        <span>🍚 飯量要求：</span>
                        <span id="order-rice" class="text-purple-600 font-black">正常飯</span>
                    </div>
                    <div class="grid grid-cols-2 gap-1 text-3xs font-bold border-t border-[#dfc7c1] pt-1">
                        <span>🥩 主菜要求：</span>
                        <span id="order-main" class="text-rose-600 font-black">雞胸肉</span>
                    </div>
                </div>
            </div>

            <!-- MIDDLE SECTION: INGREDIENT BINS / DOCK (Wood Bins - Positioned directly above bento tray to minimize distance!) -->
            <div class="pixel-bin-container p-2.5 rounded-xl border-4 border-[#4a3728] flex flex-col gap-2">
                <div class="flex justify-between items-center text-3xs font-black text-[#5c4033] border-b border-[#dfc7c1] pb-1 mb-1">
                    <span>📦 食材配料箱 (直接將配料「抓起並拖放」進下方圓便當中擺盤)</span>
                    <span class="text-red-700 font-extrabold animate-pulse">🔥 真實寫實像素風食材</span>
                </div>
                
                <!-- Bins Grid Layout -->
                <div class="grid grid-cols-5 sm:grid-cols-10 gap-1.5">
                    
                    <!-- Side Dishes & Main Dish Bins (Bins you drag food out of!) -->
                    <!-- Cabbage Bin -->
                    <div class="bg-[#ebd9c1] p-1 rounded-lg border-2 border-[#4a3728] flex flex-col items-center justify-between cursor-pointer group active:scale-95 transition-all shadow-inner relative" onpointerdown="startDragSpawn(event, 'cabbage')">
                        <span class="text-[9px] font-black text-green-900">高麗菜</span>
                        <div class="w-9 h-9 my-1" id="bin-svg-cabbage"></div>
                        <span class="text-[8px] font-extrabold text-[#7c6356] bg-amber-50 px-1 rounded">1/4大葉</span>
                    </div>

                    <!-- Veggies Bin -->
                    <div class="bg-[#ebd9c1] p-1 rounded-lg border-2 border-[#4a3728] flex flex-col items-center justify-between cursor-pointer group active:scale-95 transition-all shadow-inner relative" onpointerdown="startDragSpawn(event, 'veggies')">
                        <span class="text-[9px] font-black text-green-950">青菜</span>
                        <div class="w-9 h-9 my-1" id="bin-svg-veggies"></div>
                        <span class="text-[8px] font-extrabold text-[#7c6356] bg-amber-50 px-1 rounded">1/7份</span>
                    </div>

                    <!-- Egg Bin -->
                    <div class="bg-[#ebd9c1] p-1 rounded-lg border-2 border-[#4a3728] flex flex-col items-center justify-between cursor-pointer group active:scale-95 transition-all shadow-inner relative" onpointerdown="startDragSpawn(event, 'egg')">
                        <span class="text-[9px] font-black text-[#7c5d49]">水煮蛋</span>
                        <div class="w-9 h-9 my-1" id="bin-svg-egg"></div>
                        <span class="text-[8px] font-extrabold text-[#7c6356] bg-amber-50 px-1 rounded">半熟</span>
                    </div>

                    <!-- Broccoli Bin -->
                    <div class="bg-[#ebd9c1] p-1 rounded-lg border-2 border-[#4a3728] flex flex-col items-center justify-between cursor-pointer group active:scale-95 transition-all shadow-inner relative" onpointerdown="startDragSpawn(event, 'broccoli')">
                        <span class="text-[9px] font-black text-green-950">花椰菜</span>
                        <div class="w-9 h-9 my-1" id="bin-svg-broccoli"></div>
                        <span class="text-[8px] font-extrabold text-[#7c6356] bg-amber-50 px-1 rounded">綠椰</span>
                    </div>

                    <!-- Potato Bin -->
                    <div class="bg-[#ebd9c1] p-1 rounded-lg border-2 border-[#4a3728] flex flex-col items-center justify-between cursor-pointer group active:scale-95 transition-all shadow-inner relative" onpointerdown="startDragSpawn(event, 'potato')">
                        <span class="text-[9px] font-black text-[#5c4033]">黃金地瓜</span>
                        <div class="w-9 h-9 my-1" id="bin-svg-potato"></div>
                        <span class="text-[8px] font-extrabold text-[#7c6356] bg-amber-50 px-1 rounded">蜜地瓜</span>
                    </div>

                    <!-- Tofu Bin -->
                    <div class="bg-[#ebd9c1] p-1 rounded-lg border-2 border-[#4a3728] flex flex-col items-center justify-between cursor-pointer group active:scale-95 transition-all shadow-inner relative" onpointerdown="startDragSpawn(event, 'tofu')">
                        <span class="text-[9px] font-black text-[#5c4033]">滷豆干</span>
                        <div class="w-9 h-9 my-1" id="bin-svg-tofu"></div>
                        <span class="text-[8px] font-extrabold text-[#7c6356] bg-amber-50 px-1 rounded">五香</span>
                    </div>

                    <!-- Edamame Bin -->
                    <div class="bg-[#ebd9c1] p-1 rounded-lg border-2 border-[#4a3728] flex flex-col items-center justify-between cursor-pointer group active:scale-95 transition-all shadow-inner relative" onpointerdown="startDragSpawn(event, 'edamame')">
                        <span class="text-[9px] font-black text-green-950">毛豆</span>
                        <div class="w-9 h-9 my-1" id="bin-svg-edamame"></div>
                        <span class="text-[8px] font-extrabold text-[#7c6356] bg-amber-50 px-1 rounded">鹽水</span>
                    </div>

                    <!-- Chicken Bin -->
                    <div class="bg-[#eddcd2] p-1 rounded-lg border-2 border-[#e11d48] flex flex-col items-center justify-between cursor-pointer group active:scale-95 transition-all shadow-inner relative" onpointerdown="startDragSpawn(event, 'chicken')">
                        <span class="text-[9px] font-black text-rose-950">雞胸肉</span>
                        <div class="w-9 h-9 my-1" id="bin-svg-chicken"></div>
                        <span class="text-[8px] font-extrabold text-rose-700 bg-rose-50 px-1 rounded">嫩煎</span>
                    </div>

                    <!-- Pork Bin -->
                    <div class="bg-[#eddcd2] p-1 rounded-lg border-2 border-[#e11d48] flex flex-col items-center justify-between cursor-pointer group active:scale-95 transition-all shadow-inner relative" onpointerdown="startDragSpawn(event, 'pork')">
                        <span class="text-[9px] font-black text-rose-950">香煎豬排</span>
                        <div class="w-9 h-9 my-1" id="bin-svg-pork"></div>
                        <span class="text-[8px] font-extrabold text-rose-700 bg-rose-50 px-1 rounded">厚切</span>
                    </div>

                    <!-- Beef Bin -->
                    <div class="bg-[#eddcd2] p-1 rounded-lg border-2 border-[#e11d48] flex flex-col items-center justify-between cursor-pointer group active:scale-95 transition-all shadow-inner relative" onpointerdown="startDragSpawn(event, 'beef')">
                        <span class="text-[9px] font-black text-rose-950">牛五花</span>
                        <div class="w-9 h-9 my-1" id="bin-svg-beef"></div>
                        <span class="text-[8px] font-extrabold text-rose-700 bg-rose-50 px-1 rounded">炙燒</span>
                    </div>

                </div>
            </div>

            <!-- LOWER SECTION: THE PREPARATION WORKBENCH -->
            <div class="flex-grow grid grid-cols-1 md:grid-cols-12 gap-2 items-stretch mt-2">
                
                <!-- LEFT CABINET: Purple Rice Scoop Controls & Stats (3 Cols) -->
                <div class="md:col-span-3 bg-white p-3 rounded-xl border-4 border-[#4a3728] flex flex-col justify-between shadow-inner">
                    <!-- Purple Rice Bin -->
                    <div class="bg-[#ecd5cd] p-3 rounded-lg border-2 border-[#4a3728] text-center flex flex-col items-center shadow-inner">
                        <div class="text-xs font-black text-[#5c4033] mb-1">🟣 紫米配給盆 (點按裝盒)</div>
                        <div class="w-12 h-12 my-1 flex items-center justify-center opacity-90">
                            <svg viewBox="0 0 40 40" class="w-full h-full">
                                <rect x="4" y="10" width="32" height="24" fill="#a3707c" stroke="#4a3728" stroke-width="2.5" rx="4"/>
                                <ellipse cx="20" cy="12" rx="14" ry="6" fill="#401f3e" stroke="#4a3728" stroke-width="2.5"/>
                                <path d="M 12 11 Q 20 18 28 11" stroke="#ebd9c1" stroke-width="1.5" stroke-dasharray="2,2"/>
                            </svg>
                        </div>
                        <div class="flex gap-1.5 w-full mt-2">
                            <button onclick="setBentoRice('正常')" id="rice-btn-normal" class="flex-1 bg-purple-900 text-white text-2xs font-extrabold py-1.5 rounded border-2 border-[#4a3728] hover:bg-purple-950 transition-all">全飯</button>
                            <button onclick="setBentoRice('半飯')" id="rice-btn-half" class="flex-1 bg-yellow-600 text-white text-2xs font-extrabold py-1.5 rounded border-2 border-[#4a3728] hover:bg-yellow-700 transition-all">半飯</button>
                            <button onclick="setBentoRice('不飯')" id="rice-btn-none" class="flex-1 bg-red-600 text-white text-2xs font-extrabold py-1.5 rounded border-2 border-[#4a3728] hover:bg-red-700 transition-all">無飯</button>
                        </div>
                    </div>

                    <!-- Mini Visual Plating Indicator Board -->
                    <div class="bg-[#eddcd2] p-2.5 rounded-lg border-2 border-[#4a3728] mt-3">
                        <div class="text-3xs font-black text-[#4a3728] text-center border-b border-[#dfc7c1] pb-1.5 mb-1.5">📊 盒內裝載分析</div>
                        <div class="flex flex-col gap-1 text-3xs font-extrabold">
                            <div class="flex justify-between">
                                <span>🍚 盒內紫米：</span>
                                <span id="bento-rice-progress" class="text-purple-700">未裝</span>
                            </div>
                            <div class="flex justify-between">
                                <span>🥩 盒內主菜：</span>
                                <span id="bento-main-progress" class="text-rose-600">無</span>
                            </div>
                            <div class="flex justify-between">
                                <span>🥬 配菜數量：</span>
                                <span id="bento-sides-progress" class="text-green-700">0 / 7</span>
                            </div>
                            <!-- Added Progress bar into side cabinet to keep central area beautifully uncluttered -->
                            <div class="w-full bg-gray-200 h-1.5 rounded overflow-hidden mt-1">
                                <div id="sides-progress-bar" class="bg-green-500 h-full transition-all" style="width: 0%;"></div>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- CENTER CABINET: MAIN PADDLE BOARD & BENTO (6 Cols - Compact & Centered) -->
                <div class="md:col-span-6 bg-[#ebdcd2] rounded-xl border-4 border-[#4a3728] p-3 flex flex-col items-center justify-center relative overflow-hidden shadow-inner">
                    <!-- Subtle wood grain vector background pattern for realistic pizza kitchen counter -->
                    <div class="absolute inset-0 opacity-10 pointer-events-none" style="background-image: radial-gradient(circle at 20% 30%, #4a3728 2px, transparent 2px), radial-gradient(circle at 75% 80%, #4a3728 3px, transparent 3px);"></div>
                    
                    <!-- THE WOODEN PIZZA BOARD/PEEL PADDLE -->
                    <div class="relative flex flex-col items-center justify-center w-[250px] h-[250px] sm:w-[280px] sm:h-[280px]">
                        <!-- Elegant retro wooden bento tray shape -->
                        <div class="absolute w-[240px] h-[240px] sm:w-[270px] sm:h-[270px] bg-[#d5a57c] border-[5px] border-[#8a5b32] rounded-full shadow-2xl"></div>
                        <!-- Wooden paddle handle -->
                        <div class="absolute bottom-[-40px] w-10 h-16 bg-[#8a5b32] border-x-[5px] border-b-[5px] border-[#5e3816] rounded-b-xl"></div>
                        
                        <!-- THE REAL BENTO ROUND CONTAINER (Drop Target) -->
                        <div id="bento-box" class="absolute w-[190px] h-[190px] sm:w-[210px] sm:h-[210px] bg-[#fdfaf3] rounded-full border-8 border-[#eddcd2] shadow-inner overflow-hidden z-10 flex flex-col justify-between">
                            
                            <!-- Cardboard inner bowl concentric rings -->
                            <div class="absolute inset-0 border-4 border-[#eddcd2] rounded-full pointer-events-none z-10"></div>
                            <div class="absolute inset-1 border border-[#ebd0be] rounded-full pointer-events-none z-10"></div>
                            <!-- Circular dotted ring to guide circular plating snap -->
                            <div class="absolute inset-5 border-2 border-dashed border-[#8a5b32] border-opacity-25 rounded-full pointer-events-none z-10"></div>
                            
                            <!-- Rice base visual layer (Purple wild rice mound) -->
                            <div id="bento-rice-layer" class="absolute inset-0 rounded-full opacity-100 pointer-events-none transition-all duration-300 overflow-hidden z-10">
                                <!-- Purple Rice Dome placed dynamically -->
                            </div>

                            <!-- Placed foods drag/drop active zone -->
                            <div id="bento-drag-zone" class="absolute inset-0 z-20 overflow-hidden rounded-full">
                                <!-- Food elements sit inside here -->
                            </div>

                            <!-- Empty bento helper hint -->
                            <div id="bento-empty-hint" class="absolute inset-0 flex flex-col items-center justify-center pointer-events-none text-center p-4 z-0 opacity-45">
                                <span class="text-3xl mb-1">🍱</span>
                                <p class="text-[8px] font-extrabold text-[#5c4033] leading-relaxed">
                                    把上方配菜抓取<br>拖放進此便當盒中！
                                </p>
                            </div>
                        </div>

                    </div>
                </div>

                <!-- RIGHT CABINET: Plating Performance Gauge & Action Triggers (3 Cols) -->
                <div class="md:col-span-3 bg-white p-3 rounded-xl border-4 border-[#4a3728] flex flex-col justify-between shadow-inner">
                    
                    <!-- Plating Aesthetic Badge -->
                    <div class="bg-[#ffebeb] p-3 rounded-lg border-2 border-[#4a3728] text-center shadow-inner">
                        <div class="text-xs font-black text-[#4a3728]">✨ 擺盤美學百分比</div>
                        <div id="bento-score-progress" class="text-2xl font-black text-amber-500 my-1 animate-pulse">0%</div>
                        <p class="text-[9px] text-[#7c6356] font-bold leading-normal">與照片環形對稱越相似，從小費拿越多！</p>
                    </div>

                    <!-- Large Action Triggers (Cozy Pizza Style) -->
                    <div class="flex flex-col gap-2 mt-4">
                        <button onclick="clearBento()" class="pixel-btn-cozy bg-red-400 hover:bg-red-500 text-white font-extrabold py-2 px-3 rounded-xl text-xs flex items-center justify-center gap-1.5 shadow-md">
                            <i class="fa-solid fa-dumpster-fire"></i> 🗑| 倒掉重做
                        </button>
                        <button onclick="serveBento()" class="pixel-btn-cozy bg-[#86efac] hover:bg-green-400 font-black py-3 px-3 rounded-xl text-sm flex items-center justify-center gap-1.5 shadow-md">
                            🛎️ 完工送餐 (出餐)
                        </button>
                    </div>

                    <div class="border-t border-[#dfc7c1] pt-2.5 mt-3 text-center">
                        <span class="text-[9px] text-gray-400 font-bold leading-snug block">放錯的食材可直接拖離便當盒外，或直接點選即可單獨銷毀！</span>
                    </div>
                </div>

            </div>
        </div>

        <!-- FOOTER -->
        <footer class="mt-2 text-center text-[10px] text-slate-500 font-bold opacity-75">
            健康餐賺錢店 ‧ 披薩配料大亨模擬器 ‧ © 2026 美味健康工作室
        </footer>
    </div>

    <!-- LEVEL END SUMMARY MODAL -->
    <div id="modal-level-end" class="fixed inset-0 bg-black bg-opacity-80 flex justify-center items-center p-4 z-50 hidden">
        <div class="bg-slate-800 p-6 rounded-2xl border-4 border-slate-700 max-w-sm w-full text-center text-white">
            <span id="end-emoji" class="text-5xl block mb-2">🎉</span>
            <h4 id="end-title" class="text-2xl font-black text-amber-400 mb-1">本日營業結算</h4>
            <p id="end-subtitle" class="text-xs text-slate-400 mb-4">評價小段文...</p>
            
            <div class="bg-slate-900 p-3 rounded-lg border border-slate-700 text-left mb-4 flex flex-col gap-1 text-sm font-bold text-slate-300">
                <div class="flex justify-between">
                    <span>健康餐基礎收益 ($100/份)：</span>
                    <span id="end-base-revenue" class="text-white font-black">$0</span>
                </div>
                <div class="flex justify-between">
                    <span>完美不重疊小費 ($10/份)：</span>
                    <span id="end-tip-revenue" class="text-green-400 font-black">$0</span>
                </div>
                <div class="flex justify-between border-t border-slate-800 pt-1.5 mt-1 font-black text-base">
                    <span>本日總營業額：</span>
                    <span id="end-total-revenue" class="text-amber-400">$0</span>
                </div>
                <div class="flex justify-between">
                    <span>本日開業目標額：</span>
                    <span id="end-target-revenue" class="text-slate-400">$0</span>
                </div>
            </div>

            <p id="end-evaluation" class="text-xs font-bold text-amber-200 mb-6 bg-slate-900 p-2.5 rounded border border-slate-700">評價...</p>

            <div class="flex gap-3 justify-center">
                <!-- 修正：將原本的「店鋪列表」按鈕修改為「回到主畫面」並呼叫 showStartScreen() -->
                <button onclick="showStartScreen(); document.getElementById('modal-level-end').classList.add('hidden');" class="pixel-btn-cozy bg-slate-600 hover:bg-slate-500 text-white font-bold px-4 py-2 rounded text-xs">
                    回到主畫面
                </button>
                <button id="end-next-btn" onclick="nextLevel()" class="pixel-btn-cozy bg-green-500 hover:bg-green-600 text-white font-black px-6 py-2 rounded text-xs">
                    進入明天 ➡️
                </button>
            </div>
        </div>
    </div>

    <!-- COZY PLANNING GUIDE MODAL -->
    <div id="modal-guide" class="fixed inset-0 bg-black bg-opacity-80 flex justify-center items-center p-4 z-50 hidden">
        <div class="bg-slate-800 p-5 rounded-2xl border-4 border-slate-700 max-w-2xl w-full max-h-[85vh] overflow-y-auto text-left text-white">
            <div class="flex justify-between items-center border-b-2 border-slate-700 pb-2 mb-4">
                <h4 class="text-xl font-black text-amber-400"><i class="fa-solid fa-clipboard-list mr-2"></i>便當店營業與美學策劃</h4>
                <button onclick="toggleGuide()" class="text-slate-400 hover:text-white font-extrabold text-xl">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>

            <!-- Page 1: Levels Table -->
            <div class="mb-5">
                <h5 class="text-sm font-black text-indigo-300 mb-2"><i class="fa-solid fa-calendar-day mr-1"></i>1. 三天營業營收與難度漸進設計 (Demo版)</h5>
                <div class="overflow-x-auto">
                    <table class="w-full text-3xs border-collapse border border-slate-700 text-left bg-slate-900">
                        <thead>
                            <tr class="bg-slate-800 text-amber-400">
                                <th class="border border-slate-700 p-1.5">店鋪營業天</th>
                                <th class="border border-slate-700 p-1.5">過關營收</th>
                                <th class="border border-slate-700 p-1.5">時間 (秒)</th>
                                <th class="border border-slate-700 p-1.5">營業特色與難度提升</th>
                            </tr>
                        </thead>
                        <tbody class="font-bold text-slate-300">
                            <tr>
                                <td class="border border-slate-700 p-1.5">Day 1. 新手紫米店 (試玩)</td>
                                <td class="border border-slate-700 p-1.5 text-green-400">$100 (做1份便當)</td>
                                <td class="border border-slate-700 p-1.5">150s</td>
                                <td class="border border-slate-700 p-1.5">限定點「嫩雞胸肉 + 正常紫米飯」。時間極寬裕，適合玩家熟悉拖曳配料、對齊等操作。</td>
                            </tr>
                            <tr>
                                <td class="border border-slate-700 p-1.5">Day 2. 減脂計畫</td>
                                <td class="border border-slate-700 p-1.5 text-blue-400">$200 (做2份便當)</td>
                                <td class="border border-slate-700 p-1.5">180s</td>
                                <td class="border border-slate-700 p-1.5">解鎖「香煎豬排」及「半月紫米飯」選單，顧客開始要求不同的健康配置。</td>
                            </tr>
                            <tr>
                                <td class="border border-slate-700 p-1.5">Day 3. 教練重磅增肌</td>
                                <td class="border border-slate-700 p-1.5 text-orange-400">$300 (做3份便當)</td>
                                <td class="border border-slate-700 p-1.5">180s</td>
                                <td class="border border-slate-700 p-1.5">解鎖「炙烤牛五花」及無碳水的「不飯」選項。傑克教練耐心下降較快，考驗圓環擺盤熟練度。</td>
                            </tr>
                        </tbody>
                    </table>
                </div>
            </div>

            <!-- Page 2: Personas -->
            <div class="mb-4">
                <h5 class="text-sm font-black text-indigo-300 mb-2"><i class="fa-solid fa-user-tag mr-1"></i>2. 常客心理學與點單偏好</h5>
                <div class="grid grid-cols-1 md:grid-cols-3 gap-3 text-3xs text-slate-300">
                    <div class="bg-slate-900 p-2.5 rounded border border-slate-700">
                        <div class="text-xs font-black text-pink-400">💪 健身教練 (傑克)</div>
                        <p class="text-[9px] text-slate-500 mt-1 mb-2">講究極速優質蛋白！討厭任何食物糊成一坨，重疊會毀滅蛋白質排列。</p>
                        <div class="text-green-400"><b>完美對話：</b>「這擺盤就是我要的肌肉美學！蛋白質和配菜涇渭分明，小費拿去！」</div>
                        <div class="text-red-400 mt-1"><b>重疊生氣：</b>「搞什麼！豬排和豆干全部疊在紫米上面，這簡直是熱量災難！」</div>
                    </div>
                    <div class="bg-slate-900 p-2.5 rounded border border-slate-700">
                        <div class="text-xs font-black text-blue-400">💼 急躁上班族 (溫蒂)</div>
                        <p class="text-[9px] text-slate-500 mt-1 mb-2">分秒必爭，遲到會扣薪水，最在乎裝盒速度與食材整齊不油膩。</p>
                        <div class="text-green-400"><b>完美對話：</b>「太棒了，出餐神速而且食材放得一目了然，開線上季會吃正合適！」</div>
                        <div class="text-red-400 mt-1"><b>重疊生氣：</b>「太亂了！所有的配菜和主菜都粘在一起，吃起來超不優雅！」</div>
                    </div>
                    <div class="bg-slate-900 p-2.5 rounded border border-slate-700">
                        <div class="text-xs font-black text-purple-400">👵 養生大媽 (蘇珊)</div>
                        <p class="text-[9px] text-slate-500 mt-1 mb-2">追求相機食先與完美視覺！稍微不對稱或重疊就碎碎念拒付小費。</p>
                        <div class="text-green-400"><b>完美對話：</b>「哎呀！這高麗菜和蛋擺得太精緻好看了！家族群的朋友一定狂按讚！」</div>
                        <div class="text-red-400 mt-1"><b>重疊生氣：</b>「老闆，水煮蛋都被地瓜全壓爛了，不美觀、不養生、不給小費！」</div>
                    </div>
                </div>
            </div>

            <button onclick="toggleGuide()" class="pixel-btn-cozy bg-amber-400 text-black font-black py-2.5 w-full rounded text-sm mt-3">
                準備妥當！前往廚房配料 💰
            </button>
        </div>
    </div>

    <!-- DYNAMIC REALISTIC PIXEL ART SVG DEFINITIONS -->
    <script>
        const SVGs = {
            // Customers
            cust_jack: `<svg viewBox="0 0 100 100" class="w-full h-full"><rect x="30" y="55" width="40" height="45" fill="#2563eb" rx="5" stroke="#4a3728" stroke-width="3"/><circle cx="50" cy="40" r="18" fill="#fbcfe8" stroke="#4a3728" stroke-width="3"/><rect x="42" y="15" width="16" height="12" fill="#1e293b" rx="2" stroke="#4a3728" stroke-width="2"/><circle cx="45" cy="38" r="3" fill="#000"/><circle cx="55" cy="38" r="3" fill="#000"/><path d="M 45 48 Q 50 51 55 48" stroke="#4a3728" stroke-width="3" fill="none"/><rect x="23" y="60" width="12" height="15" fill="#fbcfe8" rx="3" stroke="#4a3728" stroke-width="2.5"/><rect x="65" y="60" width="12" height="15" fill="#fbcfe8" rx="3" stroke="#4a3728" stroke-width="2.5"/><text x="44" y="24" font-size="8" fill="#fff" font-weight="black">⚡</text></svg>`,
            cust_wendy: `<svg viewBox="0 0 100 100" class="w-full h-full"><rect x="30" y="55" width="40" height="45" fill="#db2777" rx="5" stroke="#4a3728" stroke-width="3"/><circle cx="50" cy="40" r="18" fill="#fed7aa" stroke="#4a3728" stroke-width="3"/><rect x="32" y="22" width="36" height="12" fill="#451a03" rx="4" stroke="#4a3728" stroke-width="2"/><circle cx="43" cy="38" r="3" fill="#000"/><circle cx="57" cy="38" r="3" fill="#000"/><path d="M 46 47 Q 50 45 54 47" stroke="#4a3728" stroke-width="3" fill="none"/><rect x="26" y="32" width="6" height="24" fill="#451a03" rx="2" stroke="#4a3728" stroke-width="2"/><rect x="68" y="32" width="6" height="24" fill="#451a03" rx="2" stroke="#4a3728" stroke-width="2"/></svg>`,
            cust_susan: `<svg viewBox="0 0 100 100" class="w-full h-full"><rect x="30" y="55" width="40" height="45" fill="#7c3aed" rx="5" stroke="#4a3728" stroke-width="3"/><circle cx="50" cy="40" r="18" fill="#ffedd5" stroke="#4a3728" stroke-width="3"/><path d="M 32 30 Q 50 15 68 30 Q 75 45 68 55 Q 50 60 32 55 Z" fill="#9d174d" stroke="#4a3728" stroke-width="2"/><circle cx="45" cy="38" r="2.5" fill="#000"/><circle cx="55" cy="38" r="2.5" fill="#000"/><rect x="39" y="34" width="9" height="7" fill="none" stroke="#dc2626" stroke-width="2.5" rx="1"/><rect x="52" y="34" width="9" height="7" fill="none" stroke="#dc2626" stroke-width="2.5" rx="1"/><line x1="48" y1="37" x2="52" y2="37" stroke="#dc2626" stroke-width="2.5"/><path d="M 44 47 Q 50 51 56 47" stroke="#4a3728" stroke-width="2" fill="none"/></svg>`,
            
            // Mains - Grilled style matching the user photo with retro pixel outlines
            chicken: `<svg viewBox="0 0 80 80" class="w-full h-full"><path d="M 12 38 C 12 18, 68 12, 68 38 C 68 62, 32 68, 12 38 Z" fill="#fef08a" stroke="#4a3728" stroke-width="4"/><path d="M 18 36 Q 30 25 45 32 Q 60 38 68 25" stroke="#ca8a04" stroke-width="3" fill="none"/><line x1="24" y1="20" x2="20" y2="45" stroke="#854d0e" stroke-width="3" stroke-dasharray="4,4"/><line x1="38" y1="22" x2="34" y2="52" stroke="#854d0e" stroke-width="3" stroke-dasharray="4,4"/><line x1="52" y1="24" x2="48" y2="58" stroke="#854d0e" stroke-width="3" stroke-dasharray="4,4"/><circle cx="30" cy="40" r="2" fill="#4a3728"/><circle cx="45" cy="48" r="2" fill="#4a3728"/></svg>`,
            pork: `<svg viewBox="0 0 85 75" class="w-full h-full"><rect x="8" y="10" width="69" height="55" rx="12" fill="#d97706" stroke="#4a3728" stroke-width="4"/><path d="M 8 28 C 22 28, 38 15, 77 28" stroke="#78350f" stroke-width="5" fill="none"/><line x1="16" y1="18" x2="68" y2="58" stroke="#fff" stroke-width="3.5" stroke-opacity="0.35"/><path d="M 12 44 C 30 48, 48 44, 73 46" stroke="#78350f" stroke-width="5" fill="none"/></svg>`,
            beef: `<svg viewBox="0 0 85 75" class="w-full h-full"><path d="M 8 25 Q 35 10 77 25 Q 60 45 77 60 Q 35 68 8 48 Z" fill="#7f1d1d" stroke="#4a3728" stroke-width="4"/><path d="M 15 30 Q 38 22 68 32" stroke="#ef4444" stroke-width="4.5" fill="none"/><path d="M 18 42 Q 42 36 71 45" stroke="#fca5a5" stroke-width="3.5" fill="none"/><circle cx="35" cy="35" r="2.5" fill="#fef08a"/><circle cx="50" cy="42" r="2.5" fill="#fef08a"/></svg>`,
            
            // Sides - Sized exactly to map 1/4 and 1/7 proportions
            cabbage: `<svg viewBox="0 0 100 100" class="w-full h-full"><path d="M 10 10 Q 90 10 90 90 A 80 80 0 0 1 10 10" fill="#a7f3d0" stroke="#065f46" stroke-width="4.5"/><path d="M 25 25 Q 55 35 75 65" stroke="#059669" stroke-width="4" fill="none"/><path d="M 15 45 Q 35 65 55 85" stroke="#059669" stroke-width="4" fill="none"/><path d="M 38 20 Q 48 48 12 55" stroke="#047857" stroke-width="4" fill="none"/><path d="M 58 38 Q 68 68 32 75" stroke="#047857" stroke-width="4" fill="none"/><circle cx="52" cy="52" r="14" fill="#34d399" opacity="0.45"/></svg>`,
            veggies: `<svg viewBox="0 0 50 50" class="w-full h-full"><path d="M 12 38 C 12 20, 18 8, 28 5 C 36 10, 38 22, 28 42" fill="#047857" stroke="#022c22" stroke-width="3.5"/><path d="M 16 42 C 20 30, 26 18, 28 6" stroke="#6ee7b7" stroke-width="3.5" fill="none"/><circle cx="30" cy="14" r="4.5" fill="#064e3b"/><circle cx="22" cy="28" r="3.5" fill="#064e3b"/></svg>`,
            egg: `<svg viewBox="0 0 50 40" class="w-full h-full"><ellipse cx="25" cy="20" rx="22" ry="17" fill="#ffffff" stroke="#4b5563" stroke-width="3.5" transform="rotate(-10, 25, 20)"/><circle cx="21" cy="20" r="10" fill="#f97316" stroke="#ea580c" stroke-width="3"/><circle cx="18" cy="17" r="3.5" fill="#ffffff" opacity="0.65"/></svg>`,
            broccoli: `<svg viewBox="0 0 50 50" class="w-full h-full"><rect x="20" y="30" width="10" height="15" fill="#a7f3d0" stroke="#065f46" stroke-width="3.5" rx="3"/><circle cx="16" cy="20" r="12" fill="#064e3b" stroke="#022c22" stroke-width="3.5"/><circle cx="32" cy="18" r="12" fill="#047857" stroke="#022c22" stroke-width="3.5"/><circle cx="25" cy="13" r="11" fill="#022c22" stroke="#022c22" stroke-width="3.5"/><circle cx="22" cy="16" r="3" fill="#34d399" opacity="0.45"/></svg>`,
            potato: `<svg viewBox="0 0 50 40" class="w-full h-full"><path d="M 6 20 C 6 8, 44 8, 44 20 C 44 32, 6 32, 6 20 Z" fill="#d97706" stroke="#451a03" stroke-width="3.5"/><path d="M 13 20 C 13 13, 37 13, 37 20 C 37 27, 13 27, 13 20 Z" fill="#f59e0b" stroke="#d97706" stroke-width="3"/></svg>`,
            tofu: `<svg viewBox="0 0 45 45" class="w-full h-full"><rect x="6" y="6" width="33" height="33" rx="5" fill="#7c2d12" stroke="#4a3728" stroke-width="3.5"/><line x1="6" y1="20" x2="39" y2="20" stroke="#3a1d06" stroke-width="3"/><line x1="20" y1="6" x2="20" y2="39" stroke="#3a1d06" stroke-width="3"/><circle cx="13" cy="13" r="2" fill="#fff" opacity="0.45"/></svg>`,
            edamame: `<svg viewBox="0 0 55 40" class="w-full h-full"><path d="M 5 20 C 15 10, 40 10, 50 20 C 40 30, 15 30, 5 20 Z" fill="#059669" stroke="#022c22" stroke-width="3.5"/><circle cx="16" cy="20" r="5.5" fill="#34d399"/><circle cx="27" cy="20" r="5.5" fill="#34d399"/><circle cx="38" cy="20" r="5.5" fill="#34d399"/></svg>`
        };
    </script>

    <!-- GAME ENGINE CODE -->
    <script>
        // Runtime States
        let currentLevel = 1;
        let revenue = 0;
        let levelTimer = null;
        let timeLeft = 90;
        let isMuted = false;

        // Round State
        let activeBentoRice = '未裝'; // '正常', '半飯', '不飯', '未裝'
        let placedIngredients = []; // array of { id, type, name, category, x, y, r, w, h, angle, snapped }
        
        let currentCustomer = null;
        let customerPatience = 100;
        let patienceTimer = null;

        // Metrics
        let roundBentosServed = 0;
        let roundPerfectBentos = 0;

        // PHYSICAL SIZES & COLLISION RADII (In line with 1/4 and 1/7 proportions)
        const ingredientSpecs = {
            // Cabbage wedge (occupies approx 1/4 of bento circle)
            cabbage:  { name: '高麗菜', category: 'side', w: 100, h: 100, r: 42, svg: SVGs.cabbage },
            // Standard smaller side dishes (each occupies roughly 1/7 circle area)
            veggies:  { name: '青菜',   category: 'side', w: 46, h: 46, r: 19, svg: SVGs.veggies },
            egg:      { name: '水煮蛋', category: 'side', w: 48, h: 38, r: 20, svg: SVGs.egg },
            broccoli: { name: '花椰菜', category: 'side', w: 46, h: 46, r: 20, svg: SVGs.broccoli },
            potato:   { name: '黃金地瓜',category: 'side', w: 46, h: 36, r: 19, svg: SVGs.potato },
            tofu:     { name: '滷豆干', category: 'side', w: 40, h: 40, r: 18, svg: SVGs.tofu },
            edamame:  { name: '毛豆',   category: 'side', w: 50, h: 36, r: 19, svg: SVGs.edamame },
            // Mains (delicious focal meats)
            chicken:  { name: '嫩雞胸肉',category: 'main', w: 76, h: 76, r: 32, svg: SVGs.chicken },
            pork:     { name: '香煎豬排',category: 'main', w: 82, h: 72, r: 33, svg: SVGs.pork },
            beef:     { name: '炙烤牛五花',category: 'main', w: 82, h: 72, r: 33, svg: SVGs.beef }
        };

        // 修正：調整關卡配置，Day 1 目標 $100 (只需做出 1 份)，Day 2 $200 (做 2 份)，Day 3 $300 (做 3 份)
        // 且大幅延長營業時間 (Day 1 延長至 150 秒、二三關延長至 180 秒)，難度衰減係數降低
        const levelConfig = {
            1: { title: "新手紫米店 (試玩)", target: 100, time: 150, patienceDecay: 0.05, mainsUnlocked: ['chicken'], ricesAllowed: ['正常'] },
            2: { title: "少油半飯計畫", target: 200, time: 180, patienceDecay: 0.08, mainsUnlocked: ['chicken', 'pork'], ricesAllowed: ['正常', '半飯'] },
            3: { title: "教練重磅出擊", target: 300, time: 180, patienceDecay: 0.12, mainsUnlocked: ['chicken', 'pork', 'beef'], ricesAllowed: ['正常', '半飯', '不飯'] }
        };

        const personas = [
            {
                name: "健身教練 傑克",
                avatar: SVGs.cust_jack,
                patienceDecayMult: 1.3,
                speeches: {
                    perfect: "「這紫米和高麗菜擺得太完美了！這才是精確的卡路里分配！小費拿去！」",
                    messy: "「搞什麼！豬排和豆干重疊糊在一起，這簡直是熱量災難！」",
                    normal: "「配料沒錯，但擺法太亂，今天就不付額外小費囉。」",
                    waiting: ["多給我一點紫糯米 and 極致蛋白！少點多餘油脂！", "我的心跳錶警告我快沒耐心了！", "老闆，出餐快點，肌肉不等人！"]
                }
            },
            {
                name: "急躁上班族 溫蒂",
                avatar: SVGs.cust_wendy,
                patienceDecayMult: 1.7,
                speeches: {
                    perfect: "「太驚艷了！出餐超神速，圓盒外圍排得整整齊齊、清清楚楚！一邊開會吃正好，小費拿去！」",
                    messy: "「配菜全塞在一坨，牛五花油都沾濕了雞蛋，太不爽口了！」",
                    normal: "「速度還可以，能吃飽就好，小費就免了。」",
                    waiting: ["5分鐘後有線上季會！能極速起盤嗎？", "要遲到了！要遲到了！"]
                }
            },
            {
                name: "養生系大媽 蘇珊",
                avatar: SVGs.cust_susan,
                patienceDecayMult: 1.0,
                speeches: {
                    perfect: "「哎呀！這擺盤太精緻了！深紫色的紫米飯配上翠綠高麗菜、金黃蛋黃，大媽要發朋友圈宣傳，小費收下！」",
                    messy: "「這雞肉把水煮蛋全蓋住了，看起來亂糟糟，很不養生！」",
                    normal: "「有熟是好，但這顏色 and 擺法太普通，不值大媽的小費獎勵。」",
                    waiting: ["大媽我要拍照發群組的，幫我排得像藝術品一樣漂亮！", "配菜要新鮮、少油少鹽，大媽在看著喔！"]
                }
            }
        ];

        window.onload = function() {
            renderIngredientPreviews();
            // Start context when interacting first time to satisfy browser autoplay
            document.body.addEventListener('click', () => SoundFX.init(), { once: true });
        };

        function renderIngredientPreviews() {
            // Put retro-pixel-art SVGs inside Bin containers for visual selection
            for (let [key, val] of Object.entries(ingredientSpecs)) {
                let binElem = document.getElementById(`bin-svg-${key}`);
                if (binElem) {
                    binElem.innerHTML = val.svg;
                }
            }
        }

        function toggleGuide() {
            let modal = document.getElementById('modal-guide');
            if (modal) modal.classList.toggle('hidden');
            if(!isMuted) SoundFX.play('spawn');
        }

        function toggleMusic() {
            isMuted = !isMuted;
            let btn = document.getElementById('btn-sound');
            if (!btn) return;
            if (isMuted) {
                btn.innerHTML = `<i class="fa-solid fa-volume-xmark"></i>`;
                btn.classList.add('bg-red-400');
                btn.classList.remove('bg-amber-400');
            } else {
                btn.innerHTML = `<i class="fa-solid fa-volume-high"></i>`;
                btn.classList.add('bg-amber-400');
                btn.classList.remove('bg-red-400');
                SoundFX.play('spawn');
            }
        }

        function showStartScreen() {
            document.getElementById('screen-start').classList.remove('hidden');
            document.getElementById('screen-levels').classList.add('hidden');
            document.getElementById('screen-game').classList.add('hidden');
        }

        function showLevelSelector() {
            document.getElementById('screen-start').classList.add('hidden');
            document.getElementById('screen-levels').classList.remove('hidden');
            document.getElementById('screen-game').classList.add('hidden');
            if(!isMuted) SoundFX.play('drop');
        }

        // --- GAME PLAY REGION ---
        function startLevel(lvl) {
            currentLevel = lvl;
            const config = levelConfig[currentLevel];
            
            const lvlTitle = document.getElementById('game-level-title');
            if (lvlTitle) lvlTitle.innerText = `Day ${lvl} - ${config.title}`;
            
            const targetEl = document.getElementById('game-target');
            if (targetEl) targetEl.innerText = `$${config.target}`;
            
            const revEl = document.getElementById('game-revenue');
            if (revEl) revEl.innerText = `$0`;
            
            revenue = 0;
            timeLeft = config.time;
            
            const timerEl = document.getElementById('game-timer');
            if (timerEl) {
                timerEl.innerText = `${timeLeft}s`;
                timerEl.className = "text-sm font-black text-[#4a3728]"; // 修正：初始化正確的深褐色
            }
            
            roundBentosServed = 0;
            roundPerfectBentos = 0;

            document.getElementById('screen-levels').classList.add('hidden');
            document.getElementById('screen-start').classList.add('hidden');
            document.getElementById('screen-game').classList.remove('hidden');

            updateIngredientMenuAvailability();
            clearBento();
            spawnNewCustomer();

            if (levelTimer) clearInterval(levelTimer);
            levelTimer = setInterval(() => {
                timeLeft--;
                const timerEl2 = document.getElementById('game-timer');
                if (timerEl2) {
                    timerEl2.innerText = `${timeLeft}s`;
                    if (timeLeft <= 15) {
                        // 最後 15 秒顯示亮紅色警告，並伴隨心跳音效
                        timerEl2.className = "text-sm font-black text-red-600 animate-pulse";
                        if (timeLeft % 2 === 0 && !isMuted) SoundFX.play('drag');
                    } else {
                        // 修正：時間顯示恢復為可見的 dark brown 顏色，免於白色與粉色背景重疊導致隱形
                        timerEl2.className = "text-sm font-black text-[#4a3728]";
                    }
                }

                if (timeLeft <= 0) {
                    endLevel();
                }
            }, 1000);

            if(!isMuted) SoundFX.play('perfect');
        }

        function updateIngredientMenuAvailability() {
            const config = levelConfig[currentLevel];
            
            ['chicken', 'pork', 'beef'].forEach(main => {
                let svgEl = document.getElementById(`bin-svg-${main}`);
                if (svgEl) {
                    let btn = svgEl.parentElement;
                    if (config.mainsUnlocked.includes(main)) {
                        btn.classList.remove('opacity-30', 'pointer-events-none');
                    } else {
                        btn.classList.add('opacity-30', 'pointer-events-none');
                    }
                }
            });

            ['normal', 'half', 'none'].forEach(riceOpt => {
                let id = riceOpt === 'normal' ? 'rice-btn-normal' : (riceOpt === 'half' ? 'rice-btn-half' : 'rice-btn-none');
                let btn = document.getElementById(id);
                if (btn) {
                    let valMap = { 'normal': '正常', 'half': '半飯', 'none': '不飯' };
                    if (config.ricesAllowed.includes(valMap[riceOpt])) {
                        btn.classList.remove('opacity-30', 'pointer-events-none');
                    } else {
                        btn.classList.add('opacity-30', 'pointer-events-none');
                    }
                }
            });
        }

        function spawnNewCustomer() {
            const config = levelConfig[currentLevel];
            let allowedPersonas = [...personas];
            
            if (currentLevel === 1) {
                allowedPersonas = [personas[0], personas[1]]; // Jack or Wendy
            }
            
            const personaIndex = Math.floor(Math.random() * allowedPersonas.length);
            const persona = allowedPersonas[personaIndex];
            
            const unlockedMains = config.mainsUnlocked;
            const orderedMain = unlockedMains[Math.floor(Math.random() * unlockedMains.length)];
            
            const allowedRices = config.ricesAllowed;
            const orderedRice = allowedRices[Math.floor(Math.random() * allowedRices.length)];

            currentCustomer = {
                persona: persona,
                order: {
                    rice: orderedRice,
                    main: orderedMain
                }
            };

            const avatarEl = document.getElementById('cust-avatar');
            if (avatarEl) avatarEl.innerHTML = persona.avatar;
            
            const nameEl = document.getElementById('cust-name');
            if (nameEl) nameEl.innerText = persona.name;
            
            const riceEl = document.getElementById('order-rice');
            if (riceEl) {
                riceEl.innerText = orderedRice;
                if (orderedRice === '正常') { 
                    riceEl.className = 'text-purple-300 font-extrabold bg-[#401f3e] px-1.5 py-0.2 rounded border border-purple-800'; 
                } else if (orderedRice === '半飯') { 
                    riceEl.className = 'text-yellow-400 font-extrabold bg-yellow-950 px-1.5 py-0.2 rounded border border-yellow-900'; 
                } else { 
                    riceEl.className = 'text-red-400 font-extrabold bg-red-950 px-1.5 py-0.2 rounded border border-red-900'; 
                }
            }

            const orderMainEl = document.getElementById('order-main');
            if (orderMainEl) orderMainEl.innerText = ingredientSpecs[orderedMain].name;

            // 修正：這裡正確引用 persona.speeches.waiting，而不再讀取未定義的 persona.waiting 導致 TypeError 錯誤。
            let speechList = persona.speeches.waiting;
            const bubbleEl = document.getElementById('cust-bubble');
            if (bubbleEl) bubbleEl.innerText = speechList[Math.floor(Math.random() * speechList.length)];

            customerPatience = 100;
            const patBar = document.getElementById('cust-patience-bar');
            if (patBar) patBar.style.width = '100%';
            
            const patTxt = document.getElementById('cust-patience-txt');
            if (patTxt) patTxt.innerText = "耐性十足";

            if (patienceTimer) clearInterval(patienceTimer);
            patienceTimer = setInterval(() => {
                let decayAmt = config.patienceDecay * persona.patienceDecayMult * 10;
                customerPatience -= decayAmt;
                
                if (customerPatience < 0) customerPatience = 0;
                
                const bar = document.getElementById('cust-patience-bar');
                if (bar) bar.style.width = `${customerPatience}%`;
                
                const text = document.getElementById('cust-patience-txt');
                if (text) {
                    if (customerPatience > 60) {
                        text.innerText = "耐性十足";
                        text.className = "text-2xs font-extrabold text-green-600";
                    } else if (customerPatience > 30) {
                        text.innerText = "漸漸急躁";
                        text.className = "text-2xs font-extrabold text-yellow-500";
                    } else if (customerPatience > 0) {
                        text.innerText = "極度焦急";
                        text.className = "text-2xs font-extrabold text-red-400 animate-bounce";
                    } else {
                        clearInterval(patienceTimer);
                        handleCustomerTimeout();
                    }
                }
            }, 500);

            if(!isMuted) SoundFX.play('spawn');
        }

        function handleCustomerTimeout() {
            if(!isMuted) SoundFX.play('fail');
            const bubble = document.getElementById('cust-bubble');
            if (bubble) bubble.innerText = "等太久了！大亨便當店今天動作太慢了！(生氣憤怒離去)";
            
            const patTxt = document.getElementById('cust-patience-txt');
            if (patTxt) {
                patTxt.innerText = "憤怒離去";
                patTxt.className = "text-2xs font-extrabold text-red-500";
            }

            setTimeout(() => {
                if (timeLeft > 0) spawnNewCustomer();
            }, 1800);
        }

        // --- BENTO ASSEMBLY LOGIC (PURPLE WILD RICE DOME RENDER) ---
        function setBentoRice(riceType) {
            activeBentoRice = riceType;
            let riceLayer = document.getElementById('bento-rice-layer');
            let progressTxt = document.getElementById('bento-rice-progress');

            if (riceType === '正常') {
                if (riceLayer) {
                    riceLayer.className = "absolute inset-0 opacity-100 pointer-events-none transition-all duration-300 flex items-center justify-center z-10";
                    riceLayer.innerHTML = `
                        <div class="relative w-[110px] h-[110px] sm:w-[130px] sm:h-[130px] bg-gradient-to-br from-[#401f3e] to-[#250d24] rounded-full shadow-[inset_0_4px_8px_rgba(255,255,255,0.25),3px_5px_10px_rgba(0,0,0,0.5)] border-4 border-[#5c2b59] flex flex-col items-center justify-center overflow-hidden">
                            <div class="absolute inset-0 grid grid-cols-4 gap-1 p-3 opacity-55 text-[8px]">
                                <div class="text-[#fbcfe8] font-bold">🌾</div><div class="text-[#da70d6]">🌾</div><div class="text-[#fbcfe8] font-bold">⚫</div><div class="text-[#da70d6]">🌾</div>
                                <div class="text-[#da70d6]">🌾</div><div class="text-[#ebd9c1] opacity-60">⚫</div><div class="text-[#fbcfe8] font-bold">🌾</div><div class="text-[#ebd9c1] opacity-60">⚫</div>
                                <div class="text-[#fbcfe8] font-bold">⚫</div><div class="text-[#da70d6]">🌾</div><div class="text-[#fbcfe8] font-bold">⚫</div><div class="text-[#da70d6]">🌾</div>
                            </div>
                            <span class="text-[8px] text-pink-200 font-extrabold z-10 bg-black bg-opacity-35 px-1.5 py-0.5 rounded-full">🟣 正常紫米</span>
                        </div>
                    `;
                }
                if (progressTxt) {
                    progressTxt.innerText = "正常紫米丘 🍚";
                    progressTxt.className = "text-purple-700 font-extrabold";
                }
            } else if (riceType === '半飯') {
                if (riceLayer) {
                    riceLayer.className = "absolute inset-0 opacity-100 pointer-events-none transition-all duration-300 flex items-end justify-center z-10 pb-5";
                    riceLayer.innerHTML = `
                        <div class="w-[120px] h-[60px] bg-gradient-to-br from-[#401f3e] to-[#250d24] border-t-4 border-[#5c2b59] rounded-b-full shadow-lg flex flex-col items-center justify-center overflow-hidden">
                            <span class="text-[8px] text-pink-200 font-bold bg-black bg-opacity-30 px-1 rounded-full">🌗 半飯紫米</span>
                            <div class="absolute bottom-2 grid grid-cols-6 gap-2 w-full px-4 opacity-40 text-[7px]">
                                <div class="text-[#fbcfe8]">🌾</div><div class="text-[#da70d6]">🌾</div><div>⚫</div><div class="text-[#fbcfe8]">🌾</div><div class="text-[#da70d6]">🌾</div><div>⚫</div>
                            </div>
                        </div>
                    `;
                }
                if (progressTxt) {
                    progressTxt.innerText = "半飯紫米 🌗";
                    progressTxt.className = "text-yellow-600 font-extrabold";
                }
            } else if (riceType === '不飯') {
                if (riceLayer) {
                    riceLayer.className = "absolute inset-0 opacity-0 pointer-events-none transition-all duration-300 z-10";
                    riceLayer.innerHTML = '';
                }
                if (progressTxt) {
                    progressTxt.innerText = "不飯 ❌";
                    progressTxt.className = "text-red-600 font-extrabold";
                }
            }

            if(!isMuted) SoundFX.play('drop');
            verifyAndCheckCollisions();
        }

        // --- GOOD PIZZA STYLE DRAG SPAWNING (GRAB FROM BIN INTERACTION) ---
        function startDragSpawn(event, type) {
            event.preventDefault();
            
            // Check if level has locked this main dish
            const config = levelConfig[currentLevel];
            if (ingredientSpecs[type].category === 'main' && !config.mainsUnlocked.includes(type)) {
                return; // locked main
            }

            if (activeBentoRice === '未裝') {
                setBentoRice('正常');
            }

            const spec = ingredientSpecs[type];
            if (!spec) return;

            // Enforce bento rules: maximum of 1 main dish
            if (spec.category === 'main') {
                const existingMain = placedIngredients.find(item => item.category === 'main');
                if (existingMain) {
                    removeIngredient(existingMain.id);
                }
            }

            const instanceId = `ing-${type}-${Date.now()}`;
            const itemDiv = document.createElement('div');
            itemDiv.id = instanceId;
            itemDiv.className = 'absolute bento-item select-none flex items-center justify-center dragging';
            itemDiv.style.width = `${spec.w}px`;
            itemDiv.style.height = `${spec.h}px`;
            
            // Put it exactly where pointer started
            const dragZone = document.getElementById('bento-drag-zone');
            if (!dragZone) return;
            const rect = dragZone.getBoundingClientRect();
            let startX = event.clientX - rect.left - spec.w / 2;
            let startY = event.clientY - rect.top - spec.h / 2;

            itemDiv.style.left = `${startX}px`;
            itemDiv.style.top = `${startY}px`;

            itemDiv.innerHTML = `
                <div class="w-full h-full pointer-events-none food-svg-holder">
                    ${spec.svg}
                </div>
                <div class="warning-badge absolute -top-1 -right-1 bg-red-600 text-white text-[8px] font-black w-4.5 h-4.5 flex items-center justify-center rounded-full border border-black shadow-lg hidden">
                    ⚠️
                </div>
            `;

            dragZone.appendChild(itemDiv);

            // Hide instruction banner
            const emptyHint = document.getElementById('bento-empty-hint');
            if (emptyHint) emptyHint.className = 'absolute inset-0 flex flex-col items-center justify-center pointer-events-none text-center p-6 z-0 opacity-0';

            const newItem = {
                id: instanceId,
                type: type,
                name: spec.name,
                category: spec.category,
                w: spec.w,
                h: spec.h,
                r: spec.r,
                x: startX,
                y: startY,
                angle: 0,
                snapped: false
            };

            placedIngredients.push(newItem);

            // Audio cues
            if(!isMuted) SoundFX.play('spawn');

            // Force dynamic pointer tracking on this brand new spawned item
            // Directly call a customized drag tracker for instant movement
            let active = true;
            let initialX = event.clientX - startX;
            let initialY = event.clientY - startY;

            itemDiv.setPointerCapture(event.pointerId);

            itemDiv.addEventListener('pointermove', onMove);
            itemDiv.addEventListener('pointerup', onUp);

            function onMove(e) {
                if (active) {
                    e.preventDefault();
                    let currentX = e.clientX - initialX;
                    let currentY = e.clientY - initialY;

                    const zoneW = dragZone.clientWidth;
                    const zoneH = dragZone.clientHeight;
                    const cx = zoneW / 2;
                    const cy = zoneH / 2;
                    const bentoRadius = zoneW / 2;

                    let itemCenterX = currentX + spec.w / 2;
                    let itemCenterY = currentY + spec.h / 2;

                    let dx = itemCenterX - cx;
                    let dy = itemCenterY - cy;
                    let distFromCenter = Math.sqrt(dx * dx + dy * dy);
                    let angle = Math.atan2(dy, dx);

                    // Circular lock-in ring guide
                    const R_ring = bentoRadius * 0.68;
                    const snapTolerance = 45;

                    let finalCenterX = itemCenterX;
                    let finalCenterY = itemCenterY;
                    let isSnapped = false;

                    if (Math.abs(distFromCenter - R_ring) < snapTolerance) {
                        finalCenterX = cx + Math.cos(angle) * R_ring;
                        finalCenterY = cy + Math.sin(angle) * R_ring;
                        isSnapped = true;
                    } else {
                        const paddingBuffer = 8;
                        const maxLimit = bentoRadius - Math.max(spec.w, spec.h) / 2 - paddingBuffer;
                        if (distFromCenter > maxLimit) {
                            finalCenterX = cx + Math.cos(angle) * maxLimit;
                            finalCenterY = cy + Math.sin(angle) * maxLimit;
                        }
                    }

                    currentX = finalCenterX - spec.w / 2;
                    currentY = finalCenterY - spec.h / 2;

                    itemDiv.style.left = `${currentX}px`;
                    itemDiv.style.top = `${currentY}px`;

                    const rotateRad = angle + Math.PI / 2;
                    itemDiv.style.setProperty('--item-rot', `${rotateRad}rad`);
                    itemDiv.style.transform = `rotate(${rotateRad}rad)`;

                    newItem.x = currentX;
                    newItem.y = currentY;
                    newItem.angle = angle;
                    newItem.snapped = isSnapped;

                    verifyAndCheckCollisions();
                }
            }

            function onUp(e) {
                active = false;
                itemDiv.classList.remove('dragging');
                itemDiv.removeEventListener('pointermove', onMove);
                itemDiv.removeEventListener('pointerup', onUp);

                // Check if user dropped it outside bento entirely - if so, delete!
                const zoneW = dragZone.clientWidth;
                const cx = zoneW / 2;
                const cy = dragZone.clientHeight / 2;
                const bentoRadius = zoneW / 2;

                let itemCenterX = newItem.x + spec.w / 2;
                let itemCenterY = newItem.y + spec.h / 2;
                let dist = Math.sqrt(Math.pow(itemCenterX - cx, 2) + Math.pow(itemCenterY - cy, 2));

                if (dist > bentoRadius + 15) {
                    // Dropped out of bounds, delete/trash item
                    removeIngredient(instanceId);
                } else {
                    if(!isMuted) SoundFX.play('drop');
                    // Setup normal dragging for subsequent edits
                    setupDragAndDrop(itemDiv);
                }
            }
        }

        function removeIngredient(id) {
            const index = placedIngredients.findIndex(item => item.id === id);
            if (index !== -1) {
                placedIngredients.splice(index, 1);
            }
            const elem = document.getElementById(id);
            if (elem) elem.remove();

            if (placedIngredients.length === 0) {
                const emptyHint = document.getElementById('bento-empty-hint');
                if (emptyHint) emptyHint.className = 'absolute inset-0 flex flex-col items-center justify-center pointer-events-none text-center p-6 z-0 opacity-45';
            }

            if(!isMuted) SoundFX.play('trash');
            verifyAndCheckCollisions();
        }

        // 補回先前不小心漏掉的 clearBento() 核心清空函數
        function clearBento() {
            placedIngredients = [];
            const dragZone = document.getElementById('bento-drag-zone');
            if (dragZone) {
                dragZone.innerHTML = '';
            }
            
            activeBentoRice = '未裝';
            let riceLayer = document.getElementById('bento-rice-layer');
            if (riceLayer) {
                riceLayer.className = "absolute inset-0 opacity-0 pointer-events-none transition-all duration-300 z-10";
                riceLayer.innerHTML = '';
            }

            const progressTxt = document.getElementById('bento-rice-progress');
            if (progressTxt) {
                progressTxt.innerText = "未裝";
                progressTxt.className = "text-xs font-black text-amber-500";
            }

            const emptyHint = document.getElementById('bento-empty-hint');
            if (emptyHint) {
                emptyHint.className = 'absolute inset-0 flex flex-col items-center justify-center pointer-events-none text-center p-4 z-0 opacity-45';
            }

            if (!isMuted) SoundFX.play('trash');
            verifyAndCheckCollisions();
        }

        // --- SUBSEQUENT INTERACTION DRAG (ADAPT ARROW ALTERNATIVE OR TAP TO DRAG) ---
        function setupDragAndDrop(elem) {
            let active = false;
            let currentX;
            let currentY;
            let initialX;
            let initialY;
            let xOffset = 0;
            let yOffset = 0;

            const dragZone = document.getElementById('bento-drag-zone');
            if (!dragZone) return;

            xOffset = parseInt(elem.style.left) || 0;
            yOffset = parseInt(elem.style.top) || 0;

            elem.addEventListener('pointerdown', dragStart);
            dragZone.addEventListener('pointermove', drag);
            dragZone.addEventListener('pointerup', dragEnd);

            function dragStart(e) {
                elem.setPointerCapture(e.pointerId);
                
                initialX = e.clientX - xOffset;
                initialY = e.clientY - yOffset;
                
                if (e.target === elem || elem.contains(e.target)) {
                    active = true;
                    elem.classList.add('dragging');
                    if(!isMuted) SoundFX.play('drag');
                }
            }

            function drag(e) {
                if (active) {
                    e.preventDefault();
                    
                    let targetX = e.clientX - initialX;
                    let targetY = e.clientY - initialY;

                    const zoneW = dragZone.clientWidth;
                    const zoneH = dragZone.clientHeight;
                    const cx = zoneW / 2;
                    const cy = zoneH / 2;
                    const bentoRadius = zoneW / 2;

                    const itemW = elem.clientWidth;
                    const itemH = elem.clientHeight;

                    let itemCenterX = targetX + itemW / 2;
                    let itemCenterY = targetY + itemH / 2;

                    let dx = itemCenterX - cx;
                    let dy = itemCenterY - cy;
                    let distFromCenter = Math.sqrt(dx * dx + dy * dy);
                    let angle = Math.atan2(dy, dx);

                    const R_ring = bentoRadius * 0.68; 
                    const snapTolerance = 45;

                    let finalCenterX = itemCenterX;
                    let finalCenterY = itemCenterY;
                    let isSnapped = false;

                    if (Math.abs(distFromCenter - R_ring) < snapTolerance) {
                        finalCenterX = cx + Math.cos(angle) * R_ring;
                        finalCenterY = cy + Math.sin(angle) * R_ring;
                        isSnapped = true;
                    } else {
                        const paddingBuffer = 8;
                        const maxLimit = bentoRadius - Math.max(itemW, itemH) / 2 - paddingBuffer;
                        if (distFromCenter > maxLimit) {
                            finalCenterX = cx + Math.cos(angle) * maxLimit;
                            finalCenterY = cy + Math.sin(angle) * maxLimit;
                        }
                    }

                    targetX = finalCenterX - itemW / 2;
                    targetY = finalCenterY - itemH / 2;

                    xOffset = targetX;
                    yOffset = targetY;

                    elem.style.left = `${targetX}px`;
                    elem.style.top = `${targetY}px`;

                    const rotateRad = angle + Math.PI / 2; 
                    elem.style.setProperty('--item-rot', `${rotateRad}rad`);
                    elem.style.transform = `rotate(${rotateRad}rad)`;

                    const regItem = placedIngredients.find(item => item.id === elem.id);
                    if (regItem) {
                        regItem.x = targetX;
                        regItem.y = targetY;
                        regItem.angle = angle;
                        regItem.snapped = isSnapped;
                    }

                    elem.classList.add('has-dragged');
                    verifyAndCheckCollisions();
                }
            }

            function dragEnd(e) {
                if (active) {
                    initialX = currentX;
                    initialY = currentY;
                    active = false;
                    elem.classList.remove('dragging');
                    
                    const zoneW = dragZone.clientWidth;
                    const cx = zoneW / 2;
                    const cy = dragZone.clientHeight / 2;
                    const bentoRadius = zoneW / 2;

                    let itemCenterX = parseInt(elem.style.left) + elem.clientWidth / 2;
                    let itemCenterY = parseInt(elem.style.top) + elem.clientHeight / 2;
                    let dist = Math.sqrt(Math.pow(itemCenterX - cx, 2) + Math.pow(itemCenterY - cy, 2));

                    if (dist > bentoRadius + 15) {
                        removeIngredient(elem.id);
                    } else {
                        if(!isMuted) SoundFX.play('drop');
                    }
                    
                    verifyAndCheckCollisions();
                }
            }
        }

        // --- MATH: LIVE CHORD COLLISION & RADIAL PLATING ARTISTRY GAUGE ---
        function verifyAndCheckCollisions() {
            let isPerfect = true;
            let overlappingSet = new Set();

            for (let i = 0; i < placedIngredients.length; i++) {
                const item1 = placedIngredients[i];
                const c1x = item1.x + item1.w / 2;
                const c1y = item1.y + item1.h / 2;

                for (let j = i + 1; j < placedIngredients.length; j++) {
                    const item2 = placedIngredients[j];
                    const c2x = item2.x + item2.w / 2;
                    const c2y = item2.y + item2.h / 2;

                    const dx = c1x - c2x;
                    const dy = c1y - c2y;
                    const distance = Math.sqrt(dx * dx + dy * dy);

                    const safetyOverlapBuffer = 5; 
                    const minAllowedDistance = item1.r + item2.r - safetyOverlapBuffer;

                    if (distance < minAllowedDistance) {
                        overlappingSet.add(item1.id);
                        overlappingSet.add(item2.id);
                        isPerfect = false;
                    }
                }
            }

            placedIngredients.forEach(item => {
                let elem = document.getElementById(item.id);
                if (elem) {
                    let badge = elem.querySelector('.warning-badge');
                    let holder = elem.querySelector('.food-svg-holder');
                    if (overlappingSet.has(item.id)) {
                        if (holder) holder.classList.add('item-overlap');
                        if (badge) badge.classList.remove('hidden');
                    } else {
                        if (holder) holder.classList.remove('item-overlap');
                        if (badge) badge.classList.add('hidden');
                    }
                }
            });

            // PLATING SCORE CALCULATION
            let platingScore = 0;
            if (placedIngredients.length > 0) {
                let overlapDeduction = overlappingSet.size * 12; 
                let snapCount = placedIngredients.filter(i => i.snapped).length;
                let snapRatio = snapCount / placedIngredients.length;
                let snapScore = snapRatio * 50; 

                let distributionScore = 0;
                if (placedIngredients.length >= 3) {
                    let angles = placedIngredients.map(i => i.angle).sort((a, b) => a - b);
                    angles.push(angles[0] + Math.PI * 2);
                    
                    let targetGap = (Math.PI * 2) / (angles.length - 1);
                    let gapVariance = 0;
                    for (let i = 0; i < angles.length - 1; i++) {
                        let actualGap = angles[i+1] - angles[i];
                        gapVariance += Math.pow(actualGap - targetGap, 2);
                    }
                    distributionScore = Math.max(0, 50 - Math.floor(gapVariance * 18));
                } else {
                    distributionScore = placedIngredients.length * 15; 
                }

                platingScore = Math.max(0, Math.min(100, Math.floor(snapScore + distributionScore - overlapDeduction)));
            }

            // 超強防呆：增加 strict null checks 以免卡死
            const scoreBox = document.getElementById('bento-score-progress');
            if (scoreBox) {
                scoreBox.innerText = `${platingScore}%`;
                if (platingScore >= 85) scoreBox.className = "text-2xl font-black text-green-500 my-1 animate-pulse";
                else if (platingScore >= 50) scoreBox.className = "text-2xl font-black text-amber-500 my-1";
                else scoreBox.className = "text-2xl font-black text-red-500 my-1";
            }

            const statusBox = document.getElementById('plating-status');
            if (statusBox) {
                const wasPerfect = statusBox.innerText.includes('完美');
                if (isPerfect && platingScore >= 80) {
                    statusBox.innerHTML = `✨ 擺盤完美度：${platingScore}% (獲得小費)`;
                    statusBox.className = "text-3xs font-black text-green-800 bg-[#e2f0c8] py-1 px-1.5 rounded border border-[#4a3728] shadow-sm animate-pulse";
                } else {
                    statusBox.innerHTML = `⚠️ 擺盤重疊/不均：${platingScore}% (無小費)`;
                    statusBox.className = "text-3xs font-black text-red-800 bg-[#fca5a5] py-1 px-1.5 rounded border border-[#4a3728] shadow-sm";
                    if (wasPerfect && overlappingSet.size > 0 && !isMuted) SoundFX.play('warn');
                }
            }

            // Sides and main validation
            const requiredSides = ['cabbage', 'veggies', 'egg', 'broccoli', 'potato', 'tofu', 'edamame'];
            let sidesPresent = [];
            let mainDishType = "無";

            placedIngredients.forEach(item => {
                if (item.category === 'side' && requiredSides.includes(item.type) && !sidesPresent.includes(item.type)) {
                    sidesPresent.push(item.type);
                } else if (item.category === 'main') {
                    mainDishType = item.name;
                }
            });

            let sidesCount = sidesPresent.length;

            const sideProg = document.getElementById('bento-sides-progress');
            if (sideProg) sideProg.innerText = `${sidesCount} / 7`;
            
            const progressBar = document.getElementById('sides-progress-bar');
            if (progressBar) progressBar.style.width = `${(sidesCount / 7) * 100}%`;

            const mainProg = document.getElementById('bento-main-progress');
            if (mainProg) mainProg.innerText = mainDishType;

            return {
                isPerfectPlating: isPerfect && platingScore >= 80,
                sidesCount: sidesCount,
                hasCorrectSides: sidesCount === 7,
                mainType: placedIngredients.find(i => i.category === 'main')?.type || 'none',
                platingScore: platingScore
            };
        }

        // --- SERVE ACTION (DELIVERY TO CUSTOMER) ---
        function serveBento() {
            try {
                if (!currentCustomer) return;

                const check = verifyAndCheckCollisions();
                const order = currentCustomer.order;
                const persona = currentCustomer.persona;

                if (activeBentoRice !== order.rice) {
                    if(!isMuted) SoundFX.play('fail');
                    const bubble = document.getElementById('cust-bubble');
                    if (bubble) bubble.innerText = `「等等！我要的是『${order.rice}』的紫米，這飯底做錯啦！」`;
                    return;
                }

                if (check.mainType !== order.main) {
                    if(!isMuted) SoundFX.play('fail');
                    const bubble = document.getElementById('cust-bubble');
                    if (bubble) bubble.innerText = `「主餐送錯啦！我是點『${ingredientSpecs[order.main].name}』！」`;
                    return;
                }

                if (check.sidesCount < 7) {
                    if(!isMuted) SoundFX.play('fail');
                    const bubble = document.getElementById('cust-bubble');
                    if (bubble) bubble.innerText = `「配菜少了吧！健康便當必備的 7 樣配菜都要放進去才均衡！」`;
                    return;
                }

                let basePay = 100;
                let tip = 0;
                let successSpeech = persona.speeches.normal;

                if (check.isPerfectPlating) {
                    tip = 10;
                    successSpeech = persona.speeches.perfect;
                    roundPerfectBentos++;
                    if(!isMuted) SoundFX.play('perfect');
                } else {
                    successSpeech = persona.speeches.messy;
                    if(!isMuted) SoundFX.play('normal');
                }

                let finalEarnings = basePay + tip;
                revenue += finalEarnings;
                roundBentosServed++;

                const revEl = document.getElementById('game-revenue');
                if (revEl) revEl.innerText = `$${revenue}`;
                
                const bubble = document.getElementById('cust-bubble');
                if (bubble) bubble.innerText = successSpeech;
                
                const patTxt = document.getElementById('cust-patience-txt');
                if (patTxt) {
                    patTxt.innerText = check.isPerfectPlating ? "✨ 擺盤大師級" : "🆗 勉強及格";
                    patTxt.className = "text-2xs font-extrabold text-green-400 animate-pulse";
                }
                
                // Payout float animation (Fixed: gets removed instantly after 1.2s to prevent multiple stacking)
                const bentoBox = document.getElementById('bento-box');
                if (bentoBox) {
                    const splash = document.createElement('div');
                    splash.className = "absolute top-1/2 left-1/2 bg-amber-400 text-black border-4 border-black rounded-xl px-5 py-2.5 font-black text-2xl z-50 animate-splash";
                    splash.innerHTML = `+$${finalEarnings}`;
                    bentoBox.appendChild(splash);

                    setTimeout(() => {
                        splash.remove();
                    }, 1200);
                }

                clearInterval(patienceTimer);

                // 檢查是否已達到過關目標，若達到則提早結算過關，不用等時間結束
                const config = levelConfig[currentLevel];
                if (revenue >= config.target) {
                    setTimeout(() => {
                        endLevel();
                    }, 1500);
                } else {
                    setTimeout(() => {
                        if (timeLeft > 0) {
                            clearBento();
                            spawnNewCustomer();
                        }
                    }, 2000);
                }
            } catch (err) {
                console.error("出餐發生錯誤: ", err);
            }
        }

        // --- LEVEL REPORTING SUMMARY ---
        function endLevel() {
            clearInterval(levelTimer);
            clearInterval(patienceTimer);

            const config = levelConfig[currentLevel];
            const hasPassed = revenue >= config.target;

            const emojiEl = document.getElementById('end-emoji');
            if (emojiEl) emojiEl.innerText = hasPassed ? "🎉" : "😭";
            
            const titleEl = document.getElementById('end-title');
            if (titleEl) titleEl.innerText = hasPassed ? "今日營業順利達標！" : "營業額未達標";
            
            const subEl = document.getElementById('end-subtitle');
            if (subEl) subEl.innerText = hasPassed ? `恭喜你！擺盤美學大受好評，成功過關！` : `哎呀！顧客嫌棄重疊和不均勻擺盤拒付小費，再試一次吧。`;
            
            const baseRevEl = document.getElementById('end-base-revenue');
            if (baseRevEl) baseRevEl.innerText = `$${roundBentosServed * 100}`;
            
            const tipRevEl = document.getElementById('end-tip-revenue');
            if (tipRevEl) tipRevEl.innerText = `$${roundPerfectBentos * 10}`;
            
            const totalRevEl = document.getElementById('end-total-revenue');
            if (totalRevEl) totalRevEl.innerText = `$${revenue}`;
            
            const targetRevEl = document.getElementById('end-target-revenue');
            if (targetRevEl) targetRevEl.innerText = `$${config.target}`;

            let evalTxt = "";
            if (hasPassed) {
                if (roundPerfectBentos === roundBentosServed && roundBentosServed > 0) {
                    evalTxt = `🌟 【至高無上 ‧ 披薩大師級擺盤】！你送出的每一份餐盒，配料皆如藝術般繞成一圈、完美均勻不重疊！大媽和教練全部對你五體投地！`;
                } else if (roundPerfectBentos > 0) {
                    evalTxt = `👏 表現卓越！你很善於將食材拖曳並吸附在對齊軌道上，賺取了相當豐厚的小費！準備進入明天吧！`;
                } else {
                    evalTxt = `😊 順利過關！雖然有幾次食材重疊少拿了小費，但你驚人的出餐手速依然拯救了今天的營業額！`;
                }
            } else {
                evalTxt = `⚠️ 虧本啦！顧客拒付擺盤小費！請記得：點選上方食材，沿著「圓形導軌」均勻拖曳擺放，高麗菜大片先鋪好，其他配菜平鋪不疊才能拿到小費！`;
            }
            
            const evalEl = document.getElementById('end-evaluation');
            if (evalEl) evalEl.innerText = evalTxt;

            // 修正：總關卡減為 3 關，所以下一關按鈕判定改為 currentLevel < 3
            let nextBtn = document.getElementById('end-next-btn');
            if (nextBtn) {
                if (hasPassed && currentLevel < 3) {
                    nextBtn.classList.remove('hidden');
                } else {
                    nextBtn.classList.add('hidden');
                }
            }

            const endModal = document.getElementById('modal-level-end');
            if (endModal) endModal.classList.remove('hidden');
            if(!isMuted) SoundFX.play(hasPassed ? 'perfect' : 'fail');
        }

        function nextLevel() {
            const endModal = document.getElementById('modal-level-end');
            if (endModal) endModal.classList.add('hidden');
            // 修正：關卡上限從 5 改為 3
            if (currentLevel < 3) {
                startLevel(currentLevel + 1);
            }
        }
    </script>
</body>
</html>
