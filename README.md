# Calc-pro
Offline calculator - BMI, Age, Math, scientific and currency. 

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
    <meta name="theme-color" content="#1a1a1a" />
    <meta name="apple-mobile-web-app-capable" content="yes" />
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
    <meta name="format-detection" content="telephone=no" />
    <title>Calc Pro</title>

    <!-- PWA Manifest (Embedded) -->
    <link rel="manifest" href="data:application/manifest+json,{
        \"name\": \"Calc Pro\",
        \"short_name\": \"Calc\",
        \"start_url\": \"index.html\",
        \"display\": \"standalone\",
        \"background_color\": \"#1a1a1a\",
        \"theme_color\": \"#1a1a1a\",
        \"orientation\": \"portrait-primary\",
        \"icons\": [
            {\"src\": \"data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 192 192'%3E%3Crect width='192' height='192' rx='38' fill='%231a1a1a'/%3E%3Ctext x='96' y='120' font-family='Arial,Helvetica,sans-serif' font-size='100' font-weight='bold' text-anchor='middle' fill='%23ffffff'%3EC%3C/text%3E%3C/svg%3E\", \"sizes\": \"192x192\", \"type\": \"image/svg+xml\"},
            {\"src\": \"data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 512 512'%3E%3Crect width='512' height='512' rx='100' fill='%231a1a1a'/%3E%3Ctext x='256' y='320' font-family='Arial,Helvetica,sans-serif' font-size='260' font-weight='bold' text-anchor='middle' fill='%23ffffff'%3EC%3C/text%3E%3C/svg%3E\", \"sizes\": \"512x512\", \"type\": \"image/svg+xml\"}
        ]
    }" />

    <!-- Service Worker Registration -->
    <script>
        if ('serviceWorker' in navigator) {
            window.addEventListener('load', () => {
                navigator.serviceWorker.register('data:text/javascript, self.addEventListener("install",e=>e.waitUntil(caches.open("calc-pro").then(c=>c.addAll(["index.html"])))); self.addEventListener("fetch",e=>e.respondWith(caches.match(e.request).then(r=>r||fetch(e.request))));');
            });
        }
    </script>

    <style>
        :root {
            --bg: #1a1a1a;
            --card: #252525;
            --text: #ffffff;
            --accent: #4a9eff;
            --border: #333;
            --input: #2a2a2a;
            --btn: #3a3a3a;
            --btn-hover: #4a4a4a;
            --danger: #ff6b35;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', system-ui, sans-serif;
        }

        body {
            background: var(--bg);
            color: var(--text);
            min-height: 100vh;
            line-height: 1.5;
            -webkit-tap-highlight-color: transparent;
        }

        header {
            background: var(--card);
            padding: 1rem;
            text-align: center;
            border-bottom: 1px solid var(--border);
            position: sticky;
            top: 0;
            z-index: 100;
        }

        h1 {
            font-size: 1.4rem;
            font-weight: 600;
        }

        .tabs {
            display: flex;
            overflow-x: auto;
            background: var(--card);
            border-bottom: 1px solid var(--border);
            position: sticky;
            top: 56px;
            z-index: 99;
            scrollbar-width: none;
            -webkit-overflow-scrolling: touch;
        }

        .tabs::-webkit-scrollbar { display: none; }

        .tab {
            padding: 1rem 1.3rem;
            white-space: nowrap;
            font-size: 0.9rem;
            color: #aaa;
            border-bottom: 2px solid transparent;
            transition: all 0.3s;
            flex-shrink: 0;
        }

        .tab.active {
            color: var(--accent);
            border-bottom-color: var(--accent);
            font-weight: 500;
        }

        .container {
            padding: 1.5rem;
            max-width: 500px;
            margin: 0 auto;
        }

        .calc-card {
            background: var(--card);
            border-radius: 16px;
            padding: 1.5rem;
            margin-bottom: 1.5rem;
            border: 1px solid var(--border);
            display: none;
        }

        .calc-card.active {
            display: block;
            animation: fade 0.3s ease;
        }

        @keyframes fade {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .input-group {
            margin-bottom: 1rem;
        }

        label {
            display: block;
            margin-bottom: 0.5rem;
            font-size: 0.95rem;
            color: #ddd;
        }

        input, select {
            width: 100%;
            padding: 0.85rem;
            background: var(--input);
            border: 1px solid var(--border);
            border-radius: 10px;
            color: var(--text);
            font-size: 1rem;
        }

        input:focus, select:focus {
            outline: none;
            border-color: var(--accent);
            box-shadow: 0 0 0 3px rgba(74, 158, 255, 0.2);
        }

        .btn {
            background: var(--btn);
            color: var(--text);
            border: none;
            padding: 0.85rem;
            border-radius: 10px;
            font-size: 1rem;
            font-weight: 500;
            cursor: pointer;
            transition: 0.2s;
            width: 100%;
            margin-top: 0.5rem;
        }

        .btn:hover { background: var(--btn-hover); }
        .btn-primary {
            background: var(--accent);
            font-weight: 600;
        }
        .btn-primary:hover { background: #3a8dff; }

        .result {
            margin-top: 1.5rem;
            padding: 1.2rem;
            background: rgba(74, 158, 255, 0.1);
            border: 1px solid rgba(74, 158, 255, 0.3);
            border-radius: 10px;
            text-align: center;
            font-size: 1.1rem;
            min-height: 60px;
            display: flex;
            flex-direction: column;
            justify-content: center;
        }

        .grid {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 0.6rem;
            margin-top: 1rem;
        }

        .grid-btn {
            aspect-ratio: 1;
            background: var(--btn);
            border: none;
            border-radius: 10px;
            color: var(--text);
            font-size: 1.3rem;
            font-weight: 500;
            cursor: pointer;
            transition: all 0.2s;
        }

        .grid-btn:hover {
            background: var(--btn-hover);
            transform: translateY(-2px);
        }

        .grid-btn.operator {
            background: var(--danger);
            color: white;
        }

        .grid-btn.operator:hover { background: #ff5a1f; }

        .grid-btn.equals {
            background: var(--accent);
            grid-column: span 2;
        }

        .grid-btn.zero { grid-column: span 2; }

        .display {
            background: #000;
            color: #0f0;
            padding: 1.2rem;
            border-radius: 10px;
            font-size: 2rem;
            text-align: right;
            margin-bottom: 1rem;
            min-height: 70px;
            font-family: 'Courier New', monospace;
            word-break: break-all;
            overflow: hidden;
        }

        .history {
            font-size: 0.9rem;
            color: #888;
            text-align: right;
            margin-bottom: 0.5rem;
            min-height: 24px;
        }

        .currency-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 1rem;
        }

        .bmi-category {
            margin-top: 0.6rem;
            padding: 0.5rem;
            border-radius: 8px;
            font-size: 0.9rem;
            font-weight: 500;
        }

        .underweight { background: #ffeaa7; color: #2d3436; }
        .normal { background: #55efc4; color: #2d3436; }
        .overweight { background: #fdcb6e; color: #2d3436; }
        .obese { background: #e17055; color: white; }

        footer {
            text-align: center;
            padding: 2rem 1rem;
            color: #666;
            font-size: 0.8rem;
        }

        @media (max-width: 480px) {
            .container { padding: 1rem; }
            .calc-card { padding: 1.2rem; }
            .display { font-size: 1.6rem; }
            .grid-btn { font-size: 1.1rem; }
        }
    </style>
</head>
<body>
    <header>
        <h1>Calc Pro</h1>
    </header>

    <div class="tabs" id="tabs">
        <div class="tab active" data-calc="basic">Basic</div>
        <div class="tab" data-calc="scientific">Scientific</div>
        <div class="tab" data-calc="bmi">BMI</div>
        <div class="tab" data-calc="age">Age</div>
        <div class="tab" data-calc="currency">Currency</div>
    </div>

    <div class="container">
        <!-- Basic Calculator -->
        <div class="calc-card active" id="basic">
            <div class="history" id="basic-history"></div>
            <div class="display" id="basic-display">0</div>
            <div class="grid">
                <button class="grid-btn" onclick="clearCalc('basic')">C</button>
                <button class="grid-btn" onclick="deleteLast('basic')">DEL</button>
                <button class="grid-btn operator" onclick="append('basic', '/')">/</button>
                <button class="grid-btn operator" onclick="append('basic', '*')">×</button>
                <button class="grid-btn" onclick="append('basic', '7')">7</button>
                <button class="grid-btn" onclick="append('basic', '8')">8</button>
                <button class="grid-btn" onclick="append('basic', '9')">9</button>
                <button class="grid-btn operator" onclick="append('basic', '-')">−</button>
                <button class="grid-btn" onclick="append('basic', '4')">4</button>
                <button class="grid-btn" onclick="append('basic', '5')">5</button>
                <button class="grid-btn" onclick="append('basic', '6')">6</button>
                <button class="grid-btn operator" onclick="append('basic', '+')">+</button>
                <button class="grid-btn" onclick="append('basic', '1')">1</button>
                <button class="grid-btn" onclick="append('basic', '2')">2</button>
                <button class="grid-btn" onclick="append('basic', '3')">3</button>
                <button class="grid-btn equals" onclick="calculate('basic')">=</button>
                <button class="grid-btn zero" onclick="append('basic', '0')">0</button>
                <button class="grid-btn" onclick="append('basic', '.')">.</button>
            </div>
        </div>

        <!-- Scientific Calculator -->
        <div class="calc-card" id="scientific">
            <div class="history" id="sci-history"></div>
            <div class="display" id="sci-display">0</div>
            <div class="grid" style="grid-template-columns: repeat(5, 1fr); gap: 0.5rem;">
                <button class="grid-btn" onclick="clearCalc('sci')">C</button>
                <button class="grid-btn" onclick="deleteLast('sci')">DEL</button>
                <button class="grid-btn operator" onclick="append('sci', '^')">x^y</button>
                <button class="grid-btn operator" onclick="append('sci', 'sqrt(')">√</button>
                <button class="grid-btn operator" onclick="append('sci', 'log(')">log</button>

                <button class="grid-btn" onclick="append('sci', 'sin(')">sin</button>
                <button class="grid-btn" onclick="append('sci', 'cos(')">cos</button>
                <button class="grid-btn" onclick="append('sci', 'tan(')">tan</button>
                <button class="grid-btn operator" onclick="append('sci', '/')">/</button>
                <button class="grid-btn operator" onclick="append('sci', '*')">×</button>

                <button class="grid-btn" onclick="append('sci', '7')">7</button>
                <button class="grid-btn" onclick="append('sci', '8')">8</button>
                <button class="grid-btn" onclick="append('sci', '9')">9</button>
                <button class="grid-btn operator" onclick="append('sci', '-')">−</button>
                <button class="grid-btn" onclick="append('sci', 'pi')">π</button>

                <button class="grid-btn" onclick="append('sci', '4')">4</button>
                <button class="grid-btn" onclick="append('sci', '5')">5</button>
                <button class="grid-btn" onclick="append('sci', '6')">6</button>
                <button class="grid-btn operator" onclick="append('sci', '+')">+</button>
                <button class="grid-btn" onclick="append('sci', '!')">n!</button>

                <button class="grid-btn" onclick="append('sci', '1')">1</button>
                <button class="grid-btn" onclick="append('sci', '2')">2</button>
                <button class="grid-btn" onclick="append('sci', '3')">3</button>
                <button class="grid-btn equals" onclick="calculate('sci')" style="grid-column: span 2;">=</button>

                <button class="grid-btn zero" onclick="append('sci', '0')" style="grid-column: span 2;">0</button>
                <button class="grid-btn" onclick="append('sci', '.')">.</button>
                <button class="grid-btn" onclick="append('sci', '(')">(</button>
                <button class="grid-btn" onclick="append('sci', ')')">)</button>
            </div>
        </div>

        <!-- BMI Calculator -->
        <div class="calc-card" id="bmi">
            <div class="input-group">
                <label>Weight (kg)</label>
                <input type="number" id="weight" placeholder="70.5" step="0.1" />
            </div>
            <div class="input-group">
                <label>Height (cm)</label>
                <input type="number" id="height" placeholder="170" step="0.1" />
            </div>
            <button class="btn btn-primary" onclick="calcBMI()">Calculate BMI</button>
            <div class="result" id="bmi-result">Enter values above</div>
        </div>

        <!-- Age Calculator -->
        <div class="calc-card" id="age">
            <div class="input-group">
                <label>Birth Date</label>
                <input type="date" id="birthdate" />
            </div>
            <button class="btn btn-primary" onclick="calcAge()">Calculate Age</button>
            <div class="result" id="age-result">Select your birth date</div>
        </div>

        <!-- Currency Converter -->
        <div class="calc-card" id="currency">
            <div class="currency-grid">
                <div class="input-group">
                    <label>From</label>
                    <select id="from-currency">
                        <option value="USD">USD</option>
                        <option value="EUR">EUR</option>
                        <option value="GBP">GBP</option>
                        <option value="JPY">JPY</option>
                        <option value="INR">INR</option>
                        <option value="BDT" selected>BDT</option>
                        <option value="CAD">CAD</option>
                        <option value="AUD">AUD</option>
                        <option value="CHF">CHF</option>
                        <option value="CNY">CNY</option>
                    </select>
                </div>
                <div class="input-group">
                    <label>To</label>
                    <select id="to-currency">
                        <option value="USD" selected>USD</option>
                        <option value="EUR">EUR</option>
                        <option value="GBP">GBP</option>
                        <option value="JPY">JPY</option>
                        <option value="INR">INR</option>
                        <option value="BDT">BDT</option>
                        <option value="CAD">CAD</option>
                        <option value="AUD">AUD</option>
                        <option value="CHF">CHF</option>
                        <option value="CNY">CNY</option>
                    </select>
                </div>
            </div>
            <div class="input-group">
                <label>Amount</label>
                <input type="number" id="amount" value="1" step="any" min="0" />
            </div>
            <button class="btn btn-primary" onclick="convert()">Convert</button>
            <div class="result" id="currency-result">1 BDT = 0.0085 USD</div>
        </div>
    </div>

    <footer>
        Calc Pro • Offline • No Ads • Open Source
    </footer>

    <script>
        // Tab Navigation
        document.querySelectorAll('.tab').forEach(tab => {
            tab.onclick = () => {
                document.querySelectorAll('.tab').forEach(t => t.classList.remove('active'));
                document.querySelectorAll('.calc-card').forEach(c => c.classList.remove('active'));
                tab.classList.add('active');
                document.getElementById(tab.dataset.calc).classList.add('active');
            };
        });

        // Calculator State
        const state = {
            basic: { val: '0', hist: '' },
            sci: { val: '0', hist: '' }
        };

        function append(type, char) {
            const s = state[type];
            if (s.val === '0' && char !== '.') s.val = '';
            s.val += char;
            updateDisplay(type);
        }

        function clearCalc(type) {
            state[type].val = '0';
            state[type].hist = '';
            updateDisplay(type);
            document.getElementById(type + '-history').textContent = '';
        }

        function deleteLast(type) {
            const s = state[type];
            s.val = s.val.length > 1 ? s.val.slice(0, -1) : '0';
            updateDisplay(type);
        }

        function updateDisplay(type) {
            document.getElementById(type + '-display').textContent = state[type].val;
        }

        function calculate(type) {
            const s = state[type];
            const hist = document.getElementById(type + '-history');
            const disp = document.getElementById(type + '-display');

            try {
                let expr = s.val
                    .replace(/×/g, '*')
                    .replace(/−/g, '-')
                    .replace(/\^/g, '**')
                    .replace(/pi/g, Math.PI)
                    .replace(/sqrt\(/g, 'Math.sqrt(')
                    .replace(/log\(/g, 'Math.log10(')
                    .replace(/sin\(/g, 'Math.sin(Math.PI/180*')
                    .replace(/cos\(/g, 'Math.cos(Math.PI/180*')
                    .replace(/tan\(/g, 'Math.tan(Math.PI/180*');

                // Factorial
                expr = expr.replace(/(\d+)!/g, (m, n) => {
                    if (n > 170) return 'Infinity';
                    let f = 1; for (let i = 2; i <= n; i++) f *= i; return f;
                });

                const result = eval(expr);
                const out = Number(result).toFixed(8).replace(/\.?0+$/, '') || '0';

                hist.textContent = s.val + ' =';
                s.val = out;
                disp.textContent = out;
            } catch {
                disp.textContent = 'Error';
                setTimeout(() => clearCalc(type), 1500);
            }
        }

        // BMI
        function calcBMI() {
            const w = parseFloat(document.getElementById('weight').value);
            const h = parseFloat(document.getElementById('height').value) / 100;
            const res = document.getElementById('bmi-result');

            if (!w || !h || w <= 0 || h <= 0) {
                res.innerHTML = 'Invalid input';
                return;
            }

            const bmi = (w / (h * h)).toFixed(2);
            let cat = '', cls = '';
            if (bmi < 18.5) { cat = 'Underweight'; cls = 'underweight'; }
            else if (bmi < 25) { cat = 'Normal'; cls = 'normal'; }
            else if (bmi < 30) { cat = 'Overweight'; cls = 'overweight'; }
            else { cat = 'Obese'; cls = 'obese'; }

            res.innerHTML = `<strong>BMI: ${bmi}</strong><div class="bmi-category ${cls}">${cat}</div>`;
        }

        // Age
        function calcAge() {
            const b = document.getElementById('birthdate').value;
            const res = document.getElementById('age-result');
            if (!b) { res.textContent = 'Select date'; return; }

            const birth = new Date(b);
            const now = new Date();
            if (birth > now) { res.textContent = 'Future date'; return; }

            let y = now.getFullYear() - birth.getFullYear();
            let m = now.getMonth() - birth.getMonth();
            let d = now.getDate() - birth.getDate();
            if (d < 0) { m--; d += new Date(now.getFullYear(), now.getMonth(), 0).getDate(); }
            if (m < 0) { y--; m += 12; }

            const totalDays = Math.floor((now - birth) / 86400000);
            res.innerHTML = `<strong>${y}y ${m}m ${d}d</strong><div style="font-size:0.9rem;color:#aaa;margin-top:0.4rem">${totalDays} days old</div>`;
        }

        // Currency (Offline Rates - Oct 2025)
        const rates = { USD:1, EUR:0.92, GBP:0.79, JPY:150.32, INR:83.95, BDT:118.50, CAD:1.38, AUD:1.52, CHF:0.86, CNY:7.15 };

        function convert() {
            const amt = parseFloat(document.getElementById('amount').value) || 0;
            const from = document.getElementById('from-currency').value;
            const to = document.getElementById('to-currency').value;
            const res = document.getElementById('currency-result');

            if (amt <= 0) { res.textContent = 'Enter amount'; return; }

            const result = (amt / rates[from]) * rates[to];
            const fmt = result.toLocaleString(undefined, {minimumFractionDigits: 2, maximumFractionDigits: 6});

            res.innerHTML = `<strong>${amt} ${from}</strong> = <strong style="color:var(--accent)">${fmt} ${to}</strong>
                <div style="font-size:0.85rem;color:#aaa;margin-top:0.4rem">1 ${from} = ${(rates[to]/rates[from]).toFixed(6)} ${to}</div>`;
        }

        // Init
        window.onload = () => {
            document.getElementById('birthdate').max = new Date().toISOString().split('T')[0];
            convert(); // default
        };

        // Enter key support
        document.addEventListener('keydown', e => {
            if (e.key === 'Enter') {
                const active = document.querySelector('.calc-card.active').id;
                if (active === 'bmi') calcBMI();
                else if (active === 'age') calcAge();
                else if (active === 'currency') convert();
            }
        });
    </script>
</body>
</html>
