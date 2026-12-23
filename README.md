[code_artifact.html](https://github.com/user-attachments/files/36767213/code_artifact.html)
<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>國小生專用 - 每日所需熱量與健康大冒險</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@400;600;700&family=Noto+Sans+TC:wght@400;600;800&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Noto Sans TC', sans-serif;
            background-color: #f0fdf4;
            background-image: radial-gradient(#bbf7d0 1.5px, transparent 1.5px);
            background-size: 24px 24px;
        }
        .font-kids {
            font-family: 'Fredoka', 'Noto Sans TC', sans-serif;
        }
    </style>
</head>
<body class="min-h-screen text-slate-800 p-4 md:p-8 flex flex-col items-center justify-center">

    <div class="max-w-4xl w-full space-y-6">
        
        <!-- Header -->
        <header class="text-center space-y-2">
            <div class="inline-block bg-amber-400 text-amber-950 font-bold px-4 py-1.5 rounded-full text-xs shadow-sm mb-1 border-2 border-amber-300">
                <i class="fa-solid fa-graduation-cap mr-1"></i> 國小兒童健康專用版
            </div>
            <h1 class="text-3xl md:text-4xl font-extrabold text-emerald-800 font-kids flex items-center justify-center gap-2">
                <i class="fa-solid fa-apple-whole text-rose-500 animate-bounce"></i>
                每日熱量小幫手
            </h1>
            <p class="text-slate-600 text-sm md:text-base font-medium">輸入你的身長與體重，算出每天需要補充多少元氣熱量！</p>
        </header>

        <!-- Main Card Container -->
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
            
            <!-- Left Panel: Input & Result -->
            <div class="lg:col-span-7 bg-white p-6 md:p-8 rounded-3xl shadow-xl border-4 border-emerald-200 space-y-6">
                <h2 class="text-xl font-extrabold text-emerald-700 border-b-2 border-emerald-100 pb-3 flex items-center gap-2">
                    <i class="fa-solid fa-user-astronaut text-amber-500"></i> 個人資料輸入
                </h2>

                <form id="calcForm" class="space-y-5" onsubmit="return false;">
                    <!-- 身高與體重輸入 -->
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                        <div>
                            <label class="block text-sm font-bold text-slate-700 mb-1">身高 (公分 cm)</label>
                            <div class="relative">
                                <input type="number" id="height" step="0.1" min="80" max="200" placeholder="例如：135" 
                                    class="w-full px-4 py-3 rounded-2xl border-2 border-slate-200 focus:outline-none focus:border-emerald-500 font-bold text-slate-700 text-lg pl-11" required>
                                <i class="fa-solid fa-ruler-vertical absolute left-4 top-4 text-emerald-500 text-lg"></i>
                            </div>
                        </div>

                        <div>
                            <label class="block text-sm font-bold text-slate-700 mb-1">體重 (公斤 kg)</label>
                            <div class="relative">
                                <input type="number" id="weight" step="0.1" min="10" max="150" placeholder="例如：32" 
                                    class="w-full px-4 py-3 rounded-2xl border-2 border-slate-200 focus:outline-none focus:border-emerald-500 font-bold text-slate-700 text-lg pl-11" required>
                                <i class="fa-solid fa-weight-scale absolute left-4 top-4 text-emerald-500 text-lg"></i>
                            </div>
                        </div>
                    </div>

                    <!-- 工作 / 活動強度選擇 -->
                    <div>
                        <label class="block text-sm font-bold text-slate-700 mb-2">日常活動量（你在學校都在做什麼呢？）</label>
                        <div class="grid grid-cols-3 gap-3">
                            <label class="cursor-pointer">
                                <input type="radio" name="activity" value="light" class="peer hidden" checked>
                                <div class="p-3 text-center border-2 border-slate-200 rounded-2xl peer-checked:border-emerald-500 peer-checked:bg-emerald-50 peer-checked:text-emerald-800 hover:bg-slate-50 transition-all">
                                    <div class="text-2xl mb-1">📖</div>
                                    <div class="font-bold text-sm">輕度活動</div>
                                    <div class="text-[11px] text-slate-500 mt-0.5">看書、上課、畫畫</div>
                                </div>
                            </label>

                            <label class="cursor-pointer">
                                <input type="radio" name="activity" value="moderate" class="peer hidden">
                                <div class="p-3 text-center border-2 border-slate-200 rounded-2xl peer-checked:border-amber-500 peer-checked:bg-amber-50 peer-checked:text-amber-800 hover:bg-slate-50 transition-all">
                                    <div class="text-2xl mb-1">🏃</div>
                                    <div class="font-bold text-sm">中度活動</div>
                                    <div class="text-[11px] text-slate-500 mt-0.5">下課奔跑、掃地</div>
                                </div>
                            </label>

                            <label class="cursor-pointer">
                                <input type="radio" name="activity" value="heavy" class="peer hidden">
                                <div class="p-3 text-center border-2 border-slate-200 rounded-2xl peer-checked:border-teal-500 peer-checked:bg-teal-50 peer-checked:text-teal-800 hover:bg-slate-50 transition-all">
                                    <div class="text-2xl mb-1">⚽</div>
                                    <div class="font-bold text-sm">重度活動</div>
                                    <div class="text-[11px] text-slate-500 mt-0.5">體育課、田徑、打球</div>
                                </div>
                            </label>
                        </div>
                    </div>

                    <button type="button" onclick="calculateCalories()" 
                        class="w-full py-4 bg-emerald-500 hover:bg-emerald-600 text-white font-extrabold text-lg rounded-2xl shadow-lg shadow-emerald-200 active:scale-[0.98] transition-all flex items-center justify-center gap-2 border-b-4 border-emerald-700">
                        <i class="fa-solid fa-wand-magic-sparkles"></i> 開始計算元氣能量！
                    </button>
                </form>

                <!-- 結果顯示區塊 -->
                <div id="resultBox" class="p-5 rounded-2xl bg-amber-50/80 border-2 border-amber-200 space-y-4">
                    <div class="text-center text-slate-400 font-bold py-4" id="placeholderText">
                        👈 請填寫身高與體重，按按鈕就能知道熱量囉！
                    </div>

                    <div id="resultContent" class="hidden space-y-4">
                        <div class="flex items-center justify-between pb-3 border-b border-amber-200">
                            <div>
                                <span class="text-xs font-bold text-slate-500 block">身體數值 BMI</span>
                                <span id="bmiVal" class="text-2xl font-black text-slate-800">--</span>
                            </div>
                            <div class="text-right">
                                <span class="text-xs font-bold text-slate-500 block">體重體型評估</span>
                                <span id="statusBadge" class="inline-block px-3 py-1 text-xs font-extrabold rounded-full bg-slate-200 text-slate-700">--</span>
                            </div>
                        </div>

                        <div class="bg-white p-4 rounded-xl border-2 border-amber-300 shadow-sm text-center">
                            <span class="text-xs font-extrabold text-amber-700 block mb-1">🌟 每日建議補充總熱量</span>
                            <div class="text-3xl font-black text-emerald-600" id="calorieResult">
                                -- <span class="text-base font-bold text-slate-500">大卡 (kcal)</span>
                            </div>
                            <p id="calcFormula" class="text-xs text-slate-500 font-medium mt-2">（計算公式：--）</p>
                        </div>
                    </div>
                </div>

                <!-- AI Advice Trigger Button -->
                <div id="aiSectionTrigger" class="hidden pt-2 border-t border-slate-100">
                    <button type="button" onclick="generateAiAdvice()" id="btnGetAiAdvice"
                        class="w-full py-3.5 px-4 bg-gradient-to-r from-amber-500 to-orange-500 hover:from-amber-600 hover:to-orange-600 text-white font-extrabold rounded-2xl shadow-md transition-all flex items-center justify-center gap-2 border-b-4 border-orange-700">
                        <i class="fa-solid fa-robot"></i> 呼叫 AI 營養師！調配專屬美味菜單
                    </button>
                </div>
            </div>

            <!-- Right Panel: Activity Matrix -->
            <div class="lg:col-span-5 bg-white p-6 rounded-3xl shadow-xl border-4 border-amber-200 flex flex-col justify-between space-y-4">
                <div>
                    <h2 class="text-xl font-extrabold text-amber-800 border-b-2 border-amber-100 pb-3 mb-4 flex items-center gap-2">
                        <i class="fa-solid fa-list-check text-emerald-500"></i> 熱量換算對照表
                    </h2>

                    <div class="overflow-x-auto">
                        <table class="w-full text-xs text-center border-collapse">
                            <thead>
                                <tr>
                                    <th class="p-2 bg-slate-100 rounded-tl-xl border border-slate-200 text-slate-700 font-bold">體重狀況</th>
                                    <th class="p-2 bg-emerald-100 text-emerald-900 border border-slate-200 font-bold">📖 輕度</th>
                                    <th class="p-2 bg-amber-100 text-amber-900 border border-slate-200 font-bold">🏃 中度</th>
                                    <th class="p-2 bg-teal-100 text-teal-900 border border-slate-200 font-bold rounded-tr-xl">⚽ 重度</th>
                                </tr>
                            </thead>
                            <tbody class="text-slate-700 font-medium">
                                <tr id="row-underweight" class="transition-colors">
                                    <td class="p-2 font-bold bg-amber-50 border border-slate-200 text-amber-900">體重過輕</td>
                                    <td class="p-2 border border-slate-200 cell-underweight-light">35 大卡</td>
                                    <td class="p-2 border border-slate-200 cell-underweight-moderate">40 大卡</td>
                                    <td class="p-2 border border-slate-200 cell-underweight-heavy">45 大卡</td>
                                </tr>
                                <tr id="row-normal" class="transition-colors">
                                    <td class="p-2 font-bold bg-emerald-50 border border-slate-200 text-emerald-900">體重適中</td>
                                    <td class="p-2 border border-slate-200 cell-normal-light">30 大卡</td>
                                    <td class="p-2 border border-slate-200 cell-normal-moderate">35 大卡</td>
                                    <td class="p-2 border border-slate-200 cell-normal-heavy">40 大卡</td>
                                </tr>
                                <tr id="row-overweight" class="transition-colors">
                                    <td class="p-2 font-bold bg-rose-50 border border-slate-200 text-rose-900">體重過重</td>
                                    <td class="p-2 border border-slate-200 cell-overweight-light">25~20大卡</td>
                                    <td class="p-2 border border-slate-200 cell-overweight-moderate">30 大卡</td>
                                    <td class="p-2 border border-slate-200 cell-overweight-heavy">35 大卡</td>
                                </tr>
                            </tbody>
                        </table>
                    </div>
                </div>

                <div class="p-3.5 bg-emerald-50 rounded-2xl border border-emerald-200 text-xs text-emerald-800 space-y-1">
                    <p class="font-extrabold flex items-center gap-1">
                        <i class="fa-solid fa-lightbulb text-amber-500"></i> 小朋友的知識小補帖：
                    </p>
                    <p>• 熱量是身體跑步、寫作業與長高的「超級電池燃料」！</p>
                    <p>• 計算公式：<b>每公斤需要的熱量 × 你的體重</b></p>
                </div>
            </div>

        </div>

        <!-- AI Nutrition Assistant Panel -->
        <div id="aiPanel" class="hidden bg-white p-6 md:p-8 rounded-3xl shadow-xl border-4 border-teal-200 space-y-6">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 border-b-2 border-slate-100 pb-4">
                <h2 class="text-xl font-black text-slate-800 flex items-center gap-2">
                    <i class="fa-solid fa-hat-wizard text-teal-600"></i> AI 健康大廚冒險指南
                </h2>
                <div class="flex items-center gap-2">
                    <label class="text-xs font-bold text-slate-600">喜歡的口味：</label>
                    <select id="dietPreference" class="text-xs px-3 py-2 border-2 border-slate-200 font-bold rounded-xl focus:outline-none focus:border-teal-500">
                        <option value="美味學校便當">美味學校便當</option>
                        <option value="高鈣長高餐">高鈣長高餐</option>
                        <option value="活力運動餐">活力運動餐</option>
                        <option value="美味蔬菜餐">美味蔬菜餐</option>
                    </select>
                    <button onclick="generateAiMealPlan()" class="text-xs px-3 py-2 bg-teal-100 text-teal-800 font-bold rounded-xl hover:bg-teal-200 transition-colors">
                        <i class="fa-solid fa-rotate mr-1"></i>換菜單
                    </button>
                </div>
            </div>

            <!-- Loading Spinner -->
            <div id="aiLoading" class="hidden py-10 text-center space-y-3">
                <div class="inline-block animate-spin rounded-full h-10 w-10 border-4 border-teal-500 border-t-transparent"></div>
                <p class="text-slate-600 text-sm font-bold" id="aiLoadingText">AI 小小營養師正在幫你設計有營又好吃的菜單...</p>
            </div>

            <!-- AI Content Grid -->
            <div id="aiContent" class="space-y-6">
                <!-- AI Summary Card -->
                <div class="p-4 bg-teal-50 rounded-2xl border-2 border-teal-100 text-slate-700 text-sm leading-relaxed font-medium" id="aiAdviceText">
                    <!-- Dynamic Text -->
                </div>

                <!-- Meal Plan & Image Section -->
                <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                    <div class="md:col-span-2 space-y-4">
                        <h3 class="font-extrabold text-slate-800 flex items-center gap-2">
                            <i class="fa-solid fa-utensils text-amber-500"></i> 一日三餐健康能量菜單
                        </h3>
                        <div id="mealPlanContainer" class="grid grid-cols-1 sm:grid-cols-3 gap-3">
                            <!-- Meal Cards -->
                        </div>
                    </div>

                    <!-- AI Image Preview -->
                    <div class="space-y-3">
                        <h3 class="font-extrabold text-slate-800 flex items-center gap-2">
                            <i class="fa-solid fa-image text-emerald-500"></i> 卡通美食主題圖
                        </h3>
                        <div class="relative w-full aspect-square bg-slate-50 rounded-2xl overflow-hidden border-2 border-slate-200 flex items-center justify-center">
                            <div id="imgLoading" class="hidden absolute inset-0 bg-white/80 flex flex-col items-center justify-center space-y-2 z-10">
                                <i class="fa-solid fa-spinner animate-spin text-emerald-600 text-2xl"></i>
                                <span class="text-xs font-bold text-slate-600">正在繪製美味圖片...</span>
                            </div>
                            <img id="mealImage" class="w-full h-full object-cover hidden" alt="Meal concept">
                            <div id="imgPlaceholder" class="text-slate-400 text-xs text-center p-4">
                                <i class="fa-solid fa-bowl-food text-3xl mb-2 block text-slate-300"></i>
                                生成菜單後將展示美味圖片
                            </div>
                        </div>
                        <button id="btnGenImage" onclick="generateMealImage()" class="w-full py-2.5 bg-slate-800 hover:bg-slate-900 text-white text-xs font-bold rounded-xl transition-colors flex items-center justify-center gap-1.5">
                            <i class="fa-solid fa-wand-magic-sparkles"></i> 繪製卡通美食圖
                        </button>
                    </div>
                </div>
            </div>
        </div>

    </div>

    <script>
        let userStats = null;
        let generatedMealName = '';

        function calculateCalories() {
            const heightInput = document.getElementById('height').value;
            const weightInput = document.getElementById('weight').value;
            const activityInput = document.querySelector('input[name="activity"]:checked').value;

            const height = parseFloat(heightInput);
            const weight = parseFloat(weightInput);

            if (!height || !weight || height <= 0 || weight <= 0) {
                alert('請記得填寫正確的身高與體重數字喔！');
                return;
            }

            // 1. 計算 BMI
            const heightM = height / 100;
            const bmi = weight / (heightM * heightM);
            const bmiFixed = bmi.toFixed(1);

            // 2. 兒童適用的 BMI 概估標準（依國小生平均範圍調整）
            let statusKey = '';
            let statusText = '';
            let statusBadgeClass = '';

            if (bmi < 15) {
                statusKey = 'underweight';
                statusText = '體重過輕';
                statusBadgeClass = 'bg-amber-100 text-amber-800 border border-amber-300';
            } else if (bmi <= 20) {
                statusKey = 'normal';
                statusText = '體重適中';
                statusBadgeClass = 'bg-emerald-100 text-emerald-800 border border-emerald-300';
            } else {
                statusKey = 'overweight';
                statusText = '體重過重';
                statusBadgeClass = 'bg-rose-100 text-rose-800 border border-rose-300';
            }

            // 3. 對照每公斤大卡數
            const calorieMatrix = {
                underweight: { light: 35, moderate: 40, heavy: 45 },
                normal: { light: 30, moderate: 35, heavy: 40 },
                overweight: { light: [20, 25], moderate: 30, heavy: 35 }
            };

            const activityNames = { light: '輕度活動', moderate: '中度活動', heavy: '重度活動' };
            const factor = calorieMatrix[statusKey][activityInput];
            let totalCalorieText = '';
            let formulaText = '';
            let targetCalorie = 0;

            if (Array.isArray(factor)) {
                const minCal = Math.round(factor[0] * weight);
                const maxCal = Math.round(factor[1] * weight);
                totalCalorieText = `${minCal} ~ ${maxCal} <span class="text-base font-bold text-slate-500">大卡</span>`;
                formulaText = `${factor[0]}~${factor[1]} 大卡 × ${weight} 公斤`;
                targetCalorie = Math.round((minCal + maxCal) / 2);
            } else {
                const totalCal = Math.round(factor * weight);
                totalCalorieText = `${totalCal} <span class="text-base font-bold text-slate-500">大卡</span>`;
                formulaText = `${factor} 大卡 × ${weight} 公斤`;
                targetCalorie = totalCal;
            }

            userStats = {
                height,
                weight,
                bmi: bmiFixed,
                statusText,
                activityText: activityNames[activityInput],
                targetCalorie
            };

            // 4. 更新 UI 畫面
            document.getElementById('placeholderText').classList.add('hidden');
            document.getElementById('resultContent').classList.remove('hidden');
            document.getElementById('aiSectionTrigger').classList.remove('hidden');

            document.getElementById('bmiVal').innerText = bmiFixed;
            const badge = document.getElementById('statusBadge');
            badge.innerText = statusText;
            badge.className = `inline-block px-3 py-1 text-xs font-bold rounded-full ${statusBadgeClass}`;

            document.getElementById('calorieResult').innerHTML = totalCalorieText;
            document.getElementById('calcFormula').innerText = `（計算方式：${formulaText}）`;

            highlightTableCell(statusKey, activityInput);
        }

        function highlightTableCell(statusKey, activity) {
            const allCells = document.querySelectorAll('td');
            allCells.forEach(cell => {
                cell.classList.remove('bg-emerald-200', 'bg-amber-200', 'bg-teal-200', 'font-bold', 'ring-2', 'ring-emerald-500');
            });

            const targetCell = document.querySelector(`.cell-${statusKey}-${activity}`);
            if (targetCell) {
                targetCell.classList.add('bg-emerald-200', 'font-bold', 'ring-2', 'ring-emerald-500');
            }
        }

        // ================= Gemini API Functions =================
        const API_KEY = ""; // Dynamic key handled by environment
        
        async function fetchGeminiText(prompt, systemInstruction = "") {
            const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-3-flash-preview:generateContent?key=${API_KEY}`;
            const payload = {
                contents: [{ parts: [{ text: prompt }] }],
            };
            if (systemInstruction) {
                payload.systemInstruction = { parts: [{ text: systemInstruction }] };
            }

            let retries = 3;
            let delay = 1000;
            while (retries > 0) {
                try {
                    const res = await fetch(apiUrl, {
                        method: 'POST',
                        headers: { 'Content-Type': 'application/json' },
                        body: JSON.stringify(payload)
                    });
                    if (!res.ok) throw new Error(`HTTP ${res.status}`);
                    const data = await res.json();
                    return data.candidates?.[0]?.content?.parts?.[0]?.text || "";
                } catch (err) {
                    retries--;
                    if (retries === 0) throw err;
                    await new Promise(r => setTimeout(r, delay));
                    delay *= 2;
                }
            }
        }

        async function fetchGeminiJSON(prompt, schema) {
            const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-3-flash-preview:generateContent?key=${API_KEY}`;
            const payload = {
                contents: [{ parts: [{ text: prompt }] }],
                generationConfig: {
                    responseMimeType: "application/json",
                    responseSchema: schema
                }
            };

            let retries = 3;
            let delay = 1000;
            while (retries > 0) {
                try {
                    const res = await fetch(apiUrl, {
                        method: 'POST',
                        headers: { 'Content-Type': 'application/json' },
                        body: JSON.stringify(payload)
                    });
                    if (!res.ok) throw new Error(`HTTP ${res.status}`);
                    const data = await res.json();
                    const text = data.candidates?.[0]?.content?.parts?.[0]?.text;
                    return JSON.parse(text);
                } catch (err) {
                    retries--;
                    if (retries === 0) throw err;
                    await new Promise(r => setTimeout(r, delay));
                    delay *= 2;
                }
            }
        }

        async function fetchGeminiImage(prompt) {
            const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-3.1-flash-lite-image:generateContent?key=${API_KEY}`;
            const payload = {
                contents: [{ parts: [{ text: prompt }] }],
                generationConfig: {
                    responseModalities: ['TEXT', 'IMAGE']
                }
            };

            let retries = 3;
            let delay = 1000;
            while (retries > 0) {
                try {
                    const res = await fetch(apiUrl, {
                        method: 'POST',
                        headers: { 'Content-Type': 'application/json' },
                        body: JSON.stringify(payload)
                    });
                    if (!res.ok) throw new Error(`HTTP ${res.status}`);
                    const data = await res.json();
                    const base64Data = data?.candidates?.[0]?.content?.parts?.find(p => p.inlineData)?.inlineData?.data;
                    if (base64Data) return `data:image/png;base64,${base64Data}`;
                    throw new Error("No image data returned");
                } catch (err) {
                    retries--;
                    if (retries === 0) throw err;
                    await new Promise(r => setTimeout(r, delay));
                    delay *= 2;
                }
            }
        }

        async function generateAiAdvice() {
            if (!userStats) return;

            const aiPanel = document.getElementById('aiPanel');
            const aiLoading = document.getElementById('aiLoading');
            const aiContent = document.getElementById('aiContent');

            aiPanel.classList.remove('hidden');
            aiLoading.classList.remove('hidden');
            aiContent.classList.add('hidden');
            
            aiPanel.scrollIntoView({ behavior: 'smooth' });

            try {
                const prompt = `這是國小學生的體質資訊：
- 身高: ${userStats.height} cm, 體重: ${userStats.weight} kg
- 狀態: ${userStats.statusText}
- 活動量: ${userStats.activityText}
- 每日所需熱量: ${userStats.targetCalorie} 大卡

請以親切熱情、像巧虎或親切老師的語氣，寫一段給國小學生的鼓勵話語（約 100 字）：
1. 稱讚他/她每天運動長高高。
2. 提醒多喝牛奶、多吃蔬菜少吃含糖飲料。
3. 祝福他/她成為健康活潑的好孩子！繁體中文。`;

                const systemInst = "你是一位專門為國小兒童設計健康指南的溫暖營養師大叔，說話親切活潑易懂。";
                const adviceText = await fetchGeminiText(prompt, systemInst);
                document.getElementById('aiAdviceText').innerHTML = adviceText.replace(/\n/g, '<br>');

                await generateAiMealPlan(false);

                aiLoading.classList.add('hidden');
                aiContent.classList.remove('hidden');

            } catch (err) {
                console.error(err);
                alert("AI 大廚忙碌中，請稍後再試試看喔！");
                aiLoading.classList.add('hidden');
            }
        }

        async function generateAiMealPlan(showLoading = true) {
            if (!userStats) return;

            const aiLoading = document.getElementById('aiLoading');
            const aiContent = document.getElementById('aiContent');
            const dietPref = document.getElementById('dietPreference').value;

            if (showLoading) {
                document.getElementById('aiLoadingText').innerText = `正在為你設計 ${dietPref} 菜單...`;
                aiLoading.classList.remove('hidden');
                aiContent.classList.add('hidden');
            }

            const schema = {
                type: "OBJECT",
                properties: {
                    meals: {
                        type: "ARRAY",
                        items: {
                            type: "OBJECT",
                            properties: {
                                name: { type: "STRING" },
                                calories: { type: "NUMBER" },
                                menu: { type: "STRING" },
                                focus: { type: "STRING" }
                            },
                            required: ["name", "calories", "menu", "focus"]
                        }
                    }
                },
                required: ["meals"]
            };

            const prompt = `請幫國小學生設計一日三餐（早餐、午餐、晚餐），目標總熱量為 ${userStats.targetCalorie} 大卡。
飲食喜好：${dietPref}。
請輸出 JSON 包含：
- name: 早餐/午餐/晚餐
- calories: 估算熱量
- menu: 好吃的菜色名稱（國小生喜歡且健康的食物）
- focus: 營養小提示（例如：補充高鈣幫助長高）
請使用繁體中文。`;

            try {
                const plan = await fetchGeminiJSON(prompt, schema);
                
                const container = document.getElementById('mealPlanContainer');
                container.innerHTML = '';

                if (plan && plan.meals) {
                    plan.meals.forEach((m, idx) => {
                        if (idx === 1) generatedMealName = m.menu;

                        const card = document.createElement('div');
                        card.className = "p-3 bg-amber-50/60 border-2 border-amber-200 rounded-2xl space-y-1.5 flex flex-col justify-between";
                        card.innerHTML = `
                            <div>
                                <div class="flex items-center justify-between">
                                    <span class="font-extrabold text-xs text-amber-900 bg-amber-200 px-2.5 py-0.5 rounded-full">${m.name}</span>
                                    <span class="text-xs font-bold text-slate-500">${m.calories} 大卡</span>
                                </div>
                                <p class="text-sm font-black text-slate-800 mt-2">${m.menu}</p>
                            </div>
                            <p class="text-[11px] font-bold text-emerald-700 bg-emerald-100/70 p-1.5 rounded-xl mt-2">✨ ${m.focus}</p>
                        `;
                        container.appendChild(card);
                    });
                }

                generateMealImage();

            } catch (err) {
                console.error("Meal plan error:", err);
            } finally {
                if (showLoading) {
                    aiLoading.classList.add('hidden');
                    aiContent.classList.remove('hidden');
                }
            }
        }

        async function generateMealImage() {
            const imgEl = document.getElementById('mealImage');
            const placeholder = document.getElementById('imgPlaceholder');
            const loading = document.getElementById('imgLoading');
            const btn = document.getElementById('btnGenImage');

            const menuToDraw = generatedMealName || "營養豐富美味兒童餐點與鮮奶";
            const prompt = `A colorful, cute vector cartoon illustration of a kids meal bento featuring: ${menuToDraw}. Vibrant colors, friendly anime art style, studio Ghibli aesthetic, delicious food art.`;

            loading.classList.remove('hidden');
            btn.disabled = true;

            try {
                const imgDataUrl = await fetchGeminiImage(prompt);
                imgEl.src = imgDataUrl;
                imgEl.classList.remove('hidden');
                placeholder.classList.add('hidden');
            } catch (err) {
                console.error("Image generation failed:", err);
            } finally {
                loading.classList.add('hidden');
                btn.disabled = false;
            }
        }
    </script>
</body>
</html>
