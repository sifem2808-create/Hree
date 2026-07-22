<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>أذكار وتسابيح - بوابتك اليومية</title>
    <meta name="description" content="أذكار وتسابيح يومية مع سبحة إلكترونية">
    <meta name="theme-color" content="#2c5e43">
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #f4f7f6 0%, #e8f0ec 100%);
            color: #333;
            min-height: 100vh;
            padding: 20px;
            display: flex;
            flex-direction: column;
            align-items: center;
        }

        h1 {
            color: #2c5e43;
            margin-bottom: 5px;
            font-size: 2rem;
        }

        .subtitle {
            color: #666;
            margin-bottom: 15px;
            font-size: 0.95rem;
        }

        .daily-badge {
            background: #2c5e43;
            color: white;
            padding: 10px 25px;
            border-radius: 50px;
            margin-bottom: 20px;
            display: flex;
            align-items: center;
            gap: 10px;
            font-size: 0.9rem;
            box-shadow: 0 2px 10px rgba(44, 94, 67, 0.3);
        }

        .timer {
            background: rgba(255,255,255,0.2);
            padding: 2px 10px;
            border-radius: 15px;
            font-family: monospace;
            font-size: 0.85rem;
        }

        .card {
            background-color: #fff;
            border-radius: 20px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.08);
            padding: 30px;
            width: 100%;
            max-width: 500px;
            text-align: center;
            margin-bottom: 25px;
            border: 1px solid #e8ecea;
            transition: transform 0.2s;
        }

        .card:hover { transform: translateY(-2px); }

        .featured {
            border: 2px solid #2c5e43;
            background: linear-gradient(135deg, #fff 0%, #f0f7f4 100%);
        }

        .featured-label {
            background: #2c5e43;
            color: white;
            padding: 5px 20px;
            border-radius: 20px;
            font-size: 0.85rem;
            margin-bottom: 15px;
            display: inline-block;
        }

        .zekr-text {
            font-size: 1.4rem;
            line-height: 2;
            color: #2c3e50;
            margin-bottom: 15px;
            padding: 20px;
            background-color: rgba(255,255,255,0.8);
            border-radius: 12px;
            border-right: 4px solid #2c5e43;
        }

        .zekr-translation {
            font-size: 0.85rem;
            color: #666;
            margin-bottom: 20px;
            font-style: italic;
        }

        .progress-bar {
            width: 100%;
            height: 8px;
            background-color: #e0e0e0;
            border-radius: 4px;
            margin-bottom: 20px;
            overflow: hidden;
        }

        .progress-fill {
            height: 100%;
            background: linear-gradient(90deg, #2c5e43, #27ae60);
            border-radius: 4px;
            transition: width 0.5s ease;
        }

        .counter-btn {
            background-color: #2c5e43;
            color: white;
            border: none;
            padding: 18px 40px;
            font-size: 1.3rem;
            border-radius: 50px;
            cursor: pointer;
            transition: all 0.3s;
            width: 85%;
            font-weight: 600;
        }

        .counter-btn:hover { background-color: #1e422f; transform: scale(1.02); }
        .counter-btn:active { transform: scale(0.98); }
        .counter-btn:disabled { background-color: #27ae60; cursor: default; transform: none; }
        .counter-btn.completed { background-color: #27ae60; animation: pulse 2s infinite; }

        @keyframes pulse { 0%, 100% { opacity: 1; } 50% { opacity: 0.8; } }

        .completion-status {
            margin-top: 15px;
            padding: 8px;
            border-radius: 10px;
            font-size: 0.9rem;
            color: #666;
            background: #f8f9fa;
        }

        .completion-status.done { background: #d4edda; color: #155724; }

        .tasbeeh-display {
            font-size: 3rem;
            font-weight: bold;
            color: #2c5e43;
            margin: 20px 0;
            font-family: 'Courier New', monospace;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.1);
        }

        .tasbeeh-label { font-size: 1.1rem; color: #555; margin-bottom: 15px; }

        .button-group { display: flex; gap: 10px; justify-content: center; flex-wrap: wrap; }

        .btn-secondary {
            background-color: #34495e;
            color: white;
            border: none;
            padding: 12px 25px;
            font-size: 1rem;
            border-radius: 25px;
            cursor: pointer;
            transition: all 0.3s;
        }
        .btn-secondary:hover { background-color: #2c3e50; }

        .btn-danger {
            background-color: #e74c3c;
            color: white;
            border: none;
            padding: 12px 25px;
            font-size: 1rem;
            border-radius: 25px;
            cursor: pointer;
            transition: all 0.3s;
        }
        .btn-danger:hover { background-color: #c0392b; }

        .stats {
            display: flex;
            justify-content: space-around;
            margin-top: 20px;
            padding-top: 20px;
            border-top: 1px solid #eee;
        }

        .stat-item { text-align: center; }
        .stat-value { font-size: 1.5rem; font-weight: bold; color: #2c5e43; }
        .stat-label { font-size: 0.8rem; color: #666; margin-top: 5px; }

        .history-card { text-align: right; }
        .history-card h3 { text-align: center; margin-bottom: 15px; color: #2c5e43; }
        .history-list { max-height: 200px; overflow-y: auto; }
        .history-item {
            padding: 10px;
            margin-bottom: 8px;
            background: #f8f9fa;
            border-radius: 10px;
            border-right: 3px solid #2c5e43;
            font-size: 0.9rem;
        }
        .history-item .date { font-size: 0.75rem; color: #666; margin-bottom: 5px; }
        .history-item .status { font-size: 0.8rem; margin-top: 5px; }
        .history-item .status.completed { color: #27ae60; }
        .history-item .status.pending { color: #e67e22; }
        .empty-history { text-align: center; color: #999; font-style: italic; }

        .install-btn {
            background: #27ae60;
            color: white;
            border: none;
            padding: 12px 30px;
            border-radius: 25px;
            cursor: pointer;
            font-size: 1rem;
            margin-bottom: 15px;
            display: none;
        }
        .install-btn.show { display: inline-block; }

        .toast {
            position: fixed;
            bottom: 30px;
            left: 50%;
            transform: translateX(-50%) translateY(100px);
            background-color: #2c5e43;
            color: white;
            padding: 15px 30px;
            border-radius: 50px;
            font-size: 1rem;
            opacity: 0;
            transition: all 0.3s;
            z-index: 1000;
            box-shadow: 0 4px 12px rgba(0,0,0,0.2);
        }
        .toast.show { transform: translateX(-50%) translateY(0); opacity: 1; }

        footer {
            margin-top: 20px;
            color: #999;
            font-size: 0.8rem;
            text-align: center;
        }

        @media (max-width: 480px) {
            h1 { font-size: 1.5rem; }
            .zekr-text { font-size: 1.1rem; }
            .tasbeeh-display { font-size: 2.5rem; }
            .counter-btn { width: 95%; font-size: 1.1rem; }
        }
    </style>
<base target="_blank">
</head>
<body>

    <h1>بوابة الأذكار والتسابيح</h1>
    <p class="subtitle">الذكر اليومي يتغير كل 24 ساعة</p>

    <button class="install-btn" id="installBtn" onclick="installApp()">📲 تثبيت التطبيق</button>

    <div class="daily-badge">
        <span>📅</span>
        <span id="dateDisplay"></span>
        <span class="timer" id="countdown">--:--:--</span>
    </div>

    <div class="card featured">
        <div class="featured-label">✨ الذكر اليومي</div>
        <div class="zekr-text" id="dailyZekr">"سُبْحَانَ اللهِ وَبِحَمْدِهِ: عَدَدَ خَلْقِهِ، وَرِضَا نَفْسِهِ، وَزِنَةَ عَرْشِهِ، وَمِدَادَ كَلِمَاتِهِ"</div>
        <p class="zekr-translation" id="dailyTranslation">سبحان الله وبحمده بعدد خلقه ورضا نفسه وزنة عرشه ومداد كلماته</p>
        <div class="progress-bar">
            <div class="progress-fill" id="dailyProgress" style="width: 0%"></div>
        </div>
        <button class="counter-btn" id="dailyBtn" onclick="decreaseDaily()">التكرار المطلوب: <span id="dailyCount">3</span></button>
        <div class="completion-status" id="dailyStatus">لم تكمل بعد</div>
    </div>

    <div class="card">
        <h3>السبحة الإلكترونية</h3>
        <p class="tasbeeh-label" id="tasbeehLabel">سبحان الله</p>
        <div class="tasbeeh-display" id="tasbeehCount">0</div>
        <div class="button-group">
            <button class="counter-btn" onclick="increaseTasbeeh()" style="width: auto; flex: 1;">اضغط للتسبيح</button>
        </div>
        <div class="button-group" style="margin-top: 15px;">
            <button class="btn-secondary" onclick="changeTasbeehType()">تغيير الذكر</button>
            <button class="btn-danger" onclick="resetTasbeeh()">إعادة تصفير</button>
        </div>
        <div class="stats">
            <div class="stat-item">
                <div class="stat-value" id="sessionCount">0</div>
                <div class="stat-label">هذه الجلسة</div>
            </div>
            <div class="stat-item">
                <div class="stat-value" id="totalCount">0</div>
                <div class="stat-label">الإجمالي</div>
            </div>
            <div class="stat-item">
                <div class="stat-value" id="targetCount">33</div>
                <div class="stat-label">الهدف</div>
            </div>
        </div>
    </div>

    <div class="card history-card">
        <h3>📜 سجل الأذكار السابقة</h3>
        <div id="historyList" class="history-list">
            <p class="empty-history">لا يوجد سجل بعد</p>
        </div>
    </div>

    <footer>
        صنع بحب ❤️ | أذكار وتسابيح
    </footer>

    <div class="toast" id="toast"></div>

    <script>
        const adhkar = [
            { text: '"سُبْحَانَ اللهِ وَبِحَمْدِهِ: عَدَدَ خَلْقِهِ، وَرِضَا نَفْسِهِ، وَزِنَةَ عَرْشِهِ، وَمِدَادَ كَلِمَاتِهِ"', translation: 'سبحان الله وبحمده بعدد خلقه ورضا نفسه وزنة عرشه ومداد كلماته', count: 3 },
            { text: '"اللَّهُمَّ بِكَ أَصْبَحْنَا، وَبِكَ أَمْسَيْنَا، وَبِكَ نَحْيَا، وَبِكَ نَمُوتُ، وَإِلَيْكَ النُّشُورُ"', translation: 'اللهم بك أصبحنا وبك أمسينا وبك نحيا وبك نموت وإليك النشور', count: 1 },
            { text: '"أَصْبَحْنَا عَلَى فِطْرَةِ الإِسْلاَمِ، وَعَلَى كَلِمَةِ الإِخْلاَصِ، وَعَلَى دِينِ نَبِيِّنَا مُحَمَّدٍ صلى الله عليه وسلم، وَعَلَى مِلَّةِ أَبِينَا إِبْرَاهِيمَ حَنِيفاً مُسْلِماً وَمَا كَانَ مِنَ المُشْرِكِينَ"', translation: 'أصبحنا على فطرة الإسلام وعلى كلمة الإخلاص وعلى دين نبينا محمد وعلى ملة أبينا إبراهيم حنيفاً مسلماً وما كان من المشركين', count: 1 },
            { text: '"بِسْمِ اللَّهِ الَّذِي لاَ يَضُرُّ مَعَ اسْمِهِ شَيْءٌ فِي الأَرْضِ وَلاَ فِي السَّمَاءِ، وَهُوَ السَّمِيعُ الْعَلِيمُ"', translation: 'بسم الله الذي لا يضر مع اسمه شيء في الأرض ولا في السماء وهو السميع العليم', count: 3 },
            { text: '"رَضِيتُ بِاللَّهِ رَبًّا، وَبِالإِسْلاَمِ دِيناً، وَبِمُحَمَّدٍ صلى الله عليه وسلم نَبِيّاً"', translation: 'رضيت بالله رباً وبالإسلام ديناً وبمحمد صلى الله عليه وسلم نبياً', count: 3 },
            { text: '"اللَّهُمَّ إِنِّي أَسْأَلُكَ عِلْماً نَافِعاً، وَرِزْقاً طَيِّباً، وَعَمَلاً مُتَقَبَّلاً"', translation: 'اللهم إني أسألك علما نافعاً ورزقاً طيباً وعملاً متقبلاً', count: 1 },
            { text: '"أَعُوذُ بِاللَّهِ مِنَ الشَّيْطَانِ الرَّجِيمِ"', translation: 'أعوذ بالله من الشيطان الرجيم', count: 3 }
        ];

        const tasbeehat = [
            { label: 'سبحان الله', target: 33 },
            { label: 'الحمد لله', target: 33 },
            { label: 'الله أكبر', target: 34 },
            { label: 'لا إله إلا الله', target: 100 },
            { label: 'أستغفر الله', target: 100 }
        ];

        let currentZekrIndex = 0, zekrCounter = 3, tasbeehCounter = 0, tasbeehTypeIndex = 0, sessionTotal = 0, totalCount = 0, dailyCompleted = false;
        let deferredPrompt = null;

        function getTodayString() {
            const now = new Date();
            return now.getFullYear() + '-' + String(now.getMonth()+1).padStart(2,'0') + '-' + String(now.getDate()).padStart(2,'0');
        }

        function getDayOfYear() {
            const now = new Date();
            const start = new Date(now.getFullYear(), 0, 0);
            return Math.floor((now - start) / (1000 * 60 * 60 * 24));
        }

        function getDailyZekrIndex() { return getDayOfYear() % adhkar.length; }

        function loadState() {
            const savedDate = localStorage.getItem('dailyZekrDate');
            const today = getTodayString();
            if (savedDate === today) {
                dailyCompleted = localStorage.getItem('dailyCompleted') === 'true';
                const savedCount = localStorage.getItem('dailyCounter');
                if (savedCount !== null) zekrCounter = parseInt(savedCount);
            } else {
                localStorage.setItem('dailyZekrDate', today);
                localStorage.setItem('dailyCompleted', 'false');
                dailyCompleted = false;
                zekrCounter = adhkar[getDailyZekrIndex()].count;
                localStorage.setItem('dailyCounter', zekrCounter);
            }
            const savedTotal = localStorage.getItem('tasbeehTotal');
            if (savedTotal) { totalCount = parseInt(savedTotal); document.getElementById('totalCount').innerText = totalCount; }
            renderDailyZekr(); updateProgress(); updateDailyStatus(); loadHistory();
        }

        function renderDailyZekr() {
            const idx = getDailyZekrIndex();
            currentZekrIndex = idx;
            const zekr = adhkar[idx];
            document.getElementById('dailyZekr').innerText = zekr.text;
            document.getElementById('dailyTranslation').innerText = zekr.translation;
            document.getElementById('dailyCount').innerText = zekrCounter;
            if (dailyCompleted || zekrCounter <= 0) {
                const btn = document.getElementById('dailyBtn');
                btn.innerText = '✓ تم بحمد الله'; btn.disabled = true; btn.classList.add('completed');
                document.getElementById('dailyProgress').style.width = '100%';
            }
        }

        function updateDailyStatus() {
            const status = document.getElementById('dailyStatus');
            if (dailyCompleted || zekrCounter <= 0) { status.innerText = '✅ أكملت الذكر اليومي'; status.classList.add('done'); }
            else { status.innerText = '⏳ لم تكمل بعد (' + zekrCounter + ' متبقي)'; status.classList.remove('done'); }
        }

        function updateProgress() {
            const zekr = adhkar[getDailyZekrIndex()];
            const progress = ((zekr.count - Math.max(0, zekrCounter)) / zekr.count) * 100;
            document.getElementById('dailyProgress').style.width = progress + '%';
        }

        function decreaseDaily() {
            if (zekrCounter > 1) {
                zekrCounter--; localStorage.setItem('dailyCounter', zekrCounter);
                document.getElementById('dailyCount').innerText = zekrCounter;
                updateProgress(); updateDailyStatus();
            } else {
                zekrCounter = 0; dailyCompleted = true;
                localStorage.setItem('dailyCompleted', 'true');
                localStorage.setItem('dailyCounter', '0');
                const btn = document.getElementById('dailyBtn');
                btn.innerText = '✓ تم بحمد الله'; btn.disabled = true; btn.classList.add('completed');
                document.getElementById('dailyProgress').style.width = '100%';
                updateDailyStatus(); showToast('🎉 أحسنت! أكملت الذكر اليومي'); saveToHistory(true);
            }
        }

        function saveToHistory(completed) {
            const history = JSON.parse(localStorage.getItem('zekrHistory') || '[]');
            const today = getTodayString();
            const existingIdx = history.findIndex(h => h.date === today);
            if (existingIdx !== -1) history.splice(existingIdx, 1);
            history.unshift({ date: today, text: adhkar[getDailyZekrIndex()].text.substring(0, 50) + '...', completed: completed });
            if (history.length > 7) history.pop();
            localStorage.setItem('zekrHistory', JSON.stringify(history));
            loadHistory();
        }

        function loadHistory() {
            const history = JSON.parse(localStorage.getItem('zekrHistory') || '[]');
            const list = document.getElementById('historyList');
            if (history.length === 0) { list.innerHTML = '<p class="empty-history">لا يوجد سجل بعد</p>'; return; }
            list.innerHTML = history.map(h => '<div class="history-item"><div class="date">' + h.date + '</div><div>' + h.text + '</div><div class="status ' + (h.completed ? 'completed' : 'pending') + '">' + (h.completed ? '✅ تم الإكمال' : '⏳ لم يكتمل') + '</div></div>').join('');
        }

        function showToast(message) {
            const toast = document.getElementById('toast');
            toast.innerText = message; toast.classList.add('show');
            setTimeout(() => toast.classList.remove('show'), 2500);
        }

        function updateCountdown() {
            const now = new Date();
            const tomorrow = new Date(now); tomorrow.setDate(tomorrow.getDate() + 1); tomorrow.setHours(0, 0, 0, 0);
            const diff = tomorrow - now;
            const h = Math.floor(diff / (1000 * 60 * 60));
            const m = Math.floor((diff % (1000 * 60 * 60)) / (1000 * 60));
            const s = Math.floor((diff % (1000 * 60)) / 1000);
            document.getElementById('countdown').innerText = String(h).padStart(2,'0') + ':' + String(m).padStart(2,'0') + ':' + String(s).padStart(2,'0');
            document.getElementById('dateDisplay').innerText = now.toLocaleDateString('ar-SA');
        }

        function changeTasbeehType() {
            tasbeehTypeIndex = (tasbeehTypeIndex + 1) % tasbeehat.length;
            const t = tasbeehat[tasbeehTypeIndex];
            document.getElementById('tasbeehLabel').innerText = t.label;
            document.getElementById('targetCount').innerText = t.target;
            showToast(t.label);
        }

        function increaseTasbeeh() {
            tasbeehCounter++; sessionTotal++; totalCount++;
            document.getElementById('tasbeehCount').innerText = tasbeehCounter;
            document.getElementById('sessionCount').innerText = sessionTotal;
            document.getElementById('totalCount').innerText = totalCount;
            localStorage.setItem('tasbeehTotal', totalCount);
            const target = tasbeehat[tasbeehTypeIndex].target;
            if (tasbeehCounter === target) showToast('🎉 أكملت الهدف!');
        }

        function resetTasbeeh() { tasbeehCounter = 0; document.getElementById('tasbeehCount').innerText = 0; showToast('تم التصفير'); }

        window.addEventListener('beforeinstallprompt', (e) => {
            e.preventDefault(); deferredPrompt = e;
            document.getElementById('installBtn').classList.add('show');
        });

        function installApp() {
            if (!deferredPrompt) return;
            deferredPrompt.prompt();
            deferredPrompt.userChoice.then((choiceResult) => {
                if (choiceResult.outcome === 'accepted') showToast('✅ تم تثبيت التطبيق');
                deferredPrompt = null;
                document.getElementById('installBtn').classList.remove('show');
            });
        }

        document.addEventListener('keydown', (e) => { if (e.code === 'Space') { e.preventDefault(); increaseTasbeeh(); } });

        loadState(); updateCountdown(); setInterval(updateCountdown, 1000);
        setInterval(() => {
            if (localStorage.getItem('dailyZekrDate') !== getTodayString()) {
                loadState(); showToast('🌅 يوم جديد! ذكر جديد');
            }
        }, 60000);
    </script>
</body>
</html>
