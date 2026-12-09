<!DOCTYPE html>
<html lang="uz">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>O‘roqov Mamurjon — Shaxsiy Vizitka</title>
    <style>
        :root {
            --text-main: #0f172a;
            --text-muted: #475569;
            --accent: #2563eb;
            --accent-soft: rgba(37, 99, 235, 0.1);
            --card-bg: rgba(255, 255, 255, 0.78);
            --card-border: rgba(255, 255, 255, 0.9);
            --shadow: 0 12px 32px rgba(15, 23, 42, 0.07);
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: system-ui, -apple-system, 'Segoe UI', Roboto, sans-serif;
        }

        body {
            min-height: 100vh;
            color: var(--text-main);
            background: linear-gradient(-45deg, #f0f9ff, #e0f2fe, #fdf8f6, #f0fdf4, #eef2ff);
            background-size: 400% 400%;
            animation: gradientShift 16s ease infinite;
            padding: 24px 16px 48px;
            line-height: 1.6;
            position: relative;
            overflow-x: hidden;
        }

        @keyframes gradientShift {
            0% { background-position: 0% 50%; }
            50% { background-position: 100% 50%; }
            100% { background-position: 0% 50%; }
        }

        .bg-orb {
            position: fixed;
            border-radius: 50%;
            filter: blur(65px);
            z-index: -1;
            opacity: 0.65;
            animation: floatOrb 14s ease-in-out infinite alternate;
        }
        .orb-1 {
            width: 320px;
            height: 320px;
            background: #bae6fd;
            top: -60px;
            left: -60px;
        }
        .orb-2 {
            width: 360px;
            height: 360px;
            background: #fed7aa;
            bottom: -80px;
            right: -60px;
            animation-delay: -5s;
        }
        .orb-3 {
            width: 260px;
            height: 260px;
            background: #bbf7d0;
            top: 45%;
            left: 55%;
            animation-delay: -9s;
        }

        @keyframes floatOrb {
            0% { transform: translate(0, 0) scale(1); }
            100% { transform: translate(35px, -30px) scale(1.12); }
        }

        .container {
            max-width: 760px;
            margin: 0 auto;
            display: flex;
            flex-direction: column;
            gap: 18px;
        }

        .card {
            background: var(--card-bg);
            backdrop-filter: blur(14px);
            -webkit-backdrop-filter: blur(14px);
            border: 1px solid var(--card-border);
            border-radius: 22px;
            padding: 24px;
            box-shadow: var(--shadow);
            transition: transform 0.25s ease, box-shadow 0.25s ease;
        }

        .card:hover {
            transform: translateY(-2px);
            box-shadow: 0 16px 36px rgba(15, 23, 42, 0.1);
        }

        .hero {
            text-align: center;
            padding: 32px 24px;
            position: relative;
        }

        .bg-switch {
            position: absolute;
            top: 16px;
            right: 16px;
            background: rgba(255, 255, 255, 0.85);
            border: 1px solid #cbd5e1;
            color: var(--text-muted);
            padding: 6px 12px;
            border-radius: 99px;
            font-size: 0.78rem;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.2s;
        }

        .bg-switch:hover {
            background: #ffffff;
            color: var(--accent);
            border-color: var(--accent);
        }

        .avatar {
            width: 86px;
            height: 86px;
            margin: 0 auto 14px;
            border-radius: 50%;
            background: linear-gradient(135deg, #2563eb, #0ea5e9);
            color: #ffffff;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.9rem;
            font-weight: 800;
            letter-spacing: 1px;
            box-shadow: 0 8px 20px rgba(37, 99, 235, 0.25);
        }

        h1 {
            font-size: 1.75rem;
            font-weight: 800;
            margin-bottom: 6px;
            color: #0f172a;
        }

        .subtitle {
            font-size: 1rem;
            color: var(--text-muted);
            font-weight: 500;
            margin-bottom: 12px;
        }

        .motto {
            display: inline-block;
            background: var(--accent-soft);
            color: var(--accent);
            padding: 6px 16px;
            border-radius: 99px;
            font-size: 0.88rem;
            font-weight: 700;
            margin-bottom: 12px;
        }

        .location {
            font-size: 0.86rem;
            color: var(--text-muted);
        }

        h2 {
            font-size: 1.15rem;
            font-weight: 700;
            margin-bottom: 14px;
            display: flex;
            align-items: center;
            gap: 8px;
            color: #1e293b;
        }

        .edu-list {
            display: flex;
            flex-direction: column;
            gap: 12px;
        }

        .edu-item {
            padding-left: 14px;
            border-left: 3px solid var(--accent);
        }

        .edu-title {
            font-weight: 700;
            font-size: 0.98rem;
        }

        .edu-desc {
            font-size: 0.9rem;
            color: var(--text-muted);
        }

        .grid-2 {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 16px;
        }

        .tags {
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
        }

        .tag {
            background: rgba(255, 255, 255, 0.9);
            border: 1px solid #cbd5e1;
            padding: 6px 12px;
            border-radius: 10px;
            font-size: 0.86rem;
            font-weight: 600;
            color: #1e293b;
        }

        .interests-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 12px;
        }

        .interest-box {
            background: rgba(255, 255, 255, 0.65);
            border: 1px solid #e2e8f0;
            border-radius: 14px;
            padding: 14px;
        }

        .interest-box h3 {
            font-size: 0.94rem;
            margin-bottom: 4px;
            color: #0f172a;
        }

        .interest-box p {
            font-size: 0.84rem;
            color: var(--text-muted);
            line-height: 1.45;
        }

        .contact-links {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 12px;
        }

        .contact-btn {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
            padding: 13px 16px;
            border-radius: 14px;
            text-decoration: none;
            font-weight: 700;
            font-size: 0.92rem;
            transition: transform 0.2s, opacity 0.2s;
        }

        .contact-btn:active {
            transform: scale(0.98);
        }

        .btn-tg {
            background: #0284c7;
            color: #ffffff;
        }

        .btn-mail {
            background: #ffffff;
            color: #0f172a;
            border: 1px solid #cbd5e1;
        }

        footer {
            text-align: center;
            font-size: 0.8rem;
            color: var(--text-muted);
            margin-top: 6px;
        }

        @media (max-width: 600px) {
            .grid-2, .interests-grid, .contact-links {
                grid-template-columns: 1fr;
            }
            h1 { font-size: 1.5rem; }
            .hero { padding-top: 46px; }
        }
    </style>
</head>
<body>

    <div class="bg-orb orb-1" id="orb1"></div>
    <div class="bg-orb orb-2" id="orb2"></div>
    <div class="bg-orb orb-3" id="orb3"></div>

    <div class="container">
        <section class="card hero">
            <button class="bg-switch" onclick="changePalette()">🎨 Fon rangini almashtirish</button>
            <div class="avatar">OM</div>
            <h1>O‘roqov Mamurjon</h1>
            <p class="subtitle">Bo‘lajak qurilish muhandisi | Loyihalash va arxitektura ishqibozi</p>
            <div class="motto">«Niyat, maqsad va natija»</div>
            <p class="location">📍 Shahrisabz — Toshkent, O‘zbekiston</p>
        </section>

        <section class="card">
            <h2>🎓 Ta’lim va Maqsadim</h2>
            <div class="edu-list">
                <div class="edu-item">
                    <div class="edu-title">Toshkent arxitektura-qurilish universiteti</div>
                    <div class="edu-desc">Qurilish muhandisligi yo‘nalishi — 3-kurs talabasi</div>
                </div>
                <div class="edu-item">
                    <div class="edu-title">FVV «Temurbeklar maktabi»</div>
                    <div class="edu-desc">Harbiy-akademik litsey bitiruvchisi</div>
                </div>
                <div class="edu-item">
                    <div class="edu-title">Kelajakdagi reja</div>
                    <div class="edu-desc">Zamonaviy bino-inshootlar konstruksiyasini chuqur o‘zlashtirish hamda magistratura bosqichini Germaniya yoki Shvetsariyada davom ettirish.</div>
                </div>
            </div>
        </section>

        <section class="grid-2">
            <div class="card">
                <h2>📐 Muhandislik dasturlari</h2>
                <div class="tags">
                    <span class="tag">AutoCAD</span>
                    <span class="tag">Revit</span>
                    <span class="tag">LIRA-SAPR</span>
                </div>
            </div>
            <div class="card">
                <h2>🌐 Tillar</h2>
                <div class="tags">
                    <span class="tag">O‘zbek tili (Ona tili)</span>
                    <span class="tag">Ingliz tili (IELTS tayyorgarlik)</span>
                    <span class="tag">Nemis tili (Boshlang‘ich)</span>
                </div>
            </div>
        </section>

        <section class="card">
            <h2>✨ Qiziqishlarim</h2>
            <div class="interests-grid">
                <div class="interest-box">
                    <h3>🏛️ Arxitektura va interyer</h3>
                    <p>Minimalistik uslub, funksional makon va zamonaviy qurilish yechimlari.</p>
                </div>
                <div class="interest-box">
                    <h3>⚙️ Avtomobil mexanikasi</h3>
                    <p>Klassik va muhandislik jihatidan puxta ishlangan avtomobillar tuzilishi.</p>
                </div>
                <div class="interest-box">
                    <h3>📚 Adabiyot va tarix</h3>
                    <p>Badiiy va shaxsiy rivojlanish kitoblari mutolaasi, o‘zbek she’riyati va tarix.</p>
                </div>
                <div class="interest-box">
                    <h3>🏃‍♂️ Sog‘lom turmush tarzi</h3>
                    <p>Kunlik jismoniy mashqlar, intizom va piyoda yurish odati.</p>
                </div>
            </div>
        </section>

        <section class="card">
            <h2>📬 Bog‘lanish</h2>
            <div class="contact-links">
                <a href="https://t.me/mamurjonuroqov" target="_blank" class="contact-btn btn-tg">
                    ✈️ Telegram: @mamurjonuroqov
                </a>
                <a href="mailto:mamurjonoroqov60@gmail.com" class="contact-btn btn-mail">
                    ✉️ mamurjonoroqov60@gmail.com
                </a>
            </div>
        </section>

        <footer>
            © 2026 O‘roqov Mamurjon • Shaxsiy vizitka sahifasi
        </footer>
    </div>

    <script>
        const palettes = [
            {
                bg: "linear-gradient(-45deg, #f0f9ff, #e0f2fe, #fdf8f6, #f0fdf4, #eef2ff)",
                orbs: ["#bae6fd", "#fed7aa", "#bbf7d0"]
            },
            {
                bg: "linear-gradient(-45deg, #fdf4ff, #fae8ff, #f0f9ff, #fffbeb, #f5f3ff)",
                orbs: ["#f5d0fe", "#bae6fd", "#fde68a"]
            },
            {
                bg: "linear-gradient(-45deg, #ecfdf5, #d1fae5, #f8fafc, #e0f2fe, #fefce8)",
                orbs: ["#a7f3d0", "#bae6fd", "#fef08a"]
            },
            {
                bg: "linear-gradient(-45deg, #fff7ed, #ffedd5, #f8fafc, #eff6ff, #fdf2f8)",
                orbs: ["#fed7aa", "#bfdbfe", "#fbcfe8"]
            }
        ];

        let currentIdx = 0;

        function applyPalette(idx) {
            const p = palettes[idx];
            document.body.style.background = p.bg;
            document.body.style.backgroundSize = "400% 400%";
            document.getElementById("orb1").style.background = p.orbs[0];
            document.getElementById("orb2").style.background = p.orbs[1];
            document.getElementById("orb3").style.background = p.orbs[2];
        }

        function changePalette() {
            currentIdx = (currentIdx + 1) % palettes.length;
            applyPalette(currentIdx);
        }

        setInterval(changePalette, 12000);
    </script>
</body>
</html>
