<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Lisa Elite IA | Multi-Terminal</title>
    <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;600;800&family=JetBrains+Mono:wght@500;700&display=swap" rel="stylesheet">
    <style>
        :root {
            --bg: #020408;
            --surface: #0f1218;
            --primary: #00d4ff;
            --up: #00f298;
            --down: #ff3e60;
            --text: #ffffff;
            --text-dim: #717a8c;
            --border: rgba(255, 255, 255, 0.1);
        }

        * { box-sizing: border-box; }
        body, html { 
            margin: 0; padding: 0; width: 100%; height: 100vh;
            background: var(--bg); color: var(--text); 
            font-family: 'Plus Jakarta Sans', sans-serif; overflow: hidden;
            display: flex; flex-direction: column;
        }

        /* --- HEADER & NAVEGACIÓN SUPERIOR --- */
        header {
            background: var(--surface);
            padding: 0 20px;
            height: 70px;
            display: flex;
            align-items: center;
            justify-content: space-between;
            border-bottom: 1px solid var(--border);
            z-index: 100;
        }

        .nav-tabs { display: flex; gap: 10px; }
        
        .tab-btn {
            background: transparent;
            border: 1px solid var(--border);
            color: var(--text-dim);
            padding: 10px 20px;
            border-radius: 8px;
            cursor: pointer;
            font-family: 'JetBrains Mono';
            font-weight: 700;
            font-size: 13px;
            transition: 0.3s;
        }

        .tab-btn.active {
            border-color: var(--primary);
            color: var(--primary);
            background: rgba(0, 212, 255, 0.1);
            box-shadow: 0 0 15px rgba(0, 212, 255, 0.15);
        }

        /* --- ÁREA DE CONTENIDO --- */
        .content-container { flex: 1; position: relative; overflow: hidden; }

        .panel {
            position: absolute;
            top: 0; left: 0; width: 100%; height: 100%;
            display: none; /* Ocultos por defecto */
            padding: 20px;
            overflow-y: auto;
        }

        .panel.active { display: flex; flex-direction: column; }

        /* --- ESTILOS ESPECÍFICOS --- */
        #market-list {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
            gap: 15px;
        }

        .asset-card {
            background: #11151d;
            border-radius: 12px; padding: 20px;
            border: 1px solid var(--border);
        }

        /* IA MERY CHAT */
        #chat-scroller {
            flex: 1; display: flex; flex-direction: column; gap: 15px;
            padding-bottom: 80px;
        }

        .msg { max-width: 80%; padding: 15px; border-radius: 12px; font-size: 14px; }
        .msg.ia { align-self: flex-start; background: #161b22; border: 1px solid var(--border); }
        .msg.user { align-self: flex-end; background: var(--primary); color: #000; font-weight: 700; }

        .input-area {
            position: fixed; bottom: 20px; left: 50%; transform: translateX(-50%);
            width: 90%; max-width: 800px;
        }

        .input-box {
            background: #1a1f29; border-radius: 12px; display: flex;
            padding: 10px 20px; border: 1px solid var(--primary);
            box-shadow: 0 0 20px rgba(0, 0, 0, 0.5);
        }

        .input-box input { flex: 1; background: transparent; border: none; color: white; outline: none; }

        /* SCROLLBAR */
        ::-webkit-scrollbar { width: 5px; }
        ::-webkit-scrollbar-thumb { background: var(--border); border-radius: 10px; }

    </style>
</head>
<body>

<header>
    <div class="logo" style="font-weight:800; letter-spacing:1px;">LISA <span>ELITE</span></div>
    
    <nav class="nav-tabs">
        <button class="tab-btn active" onclick="switchTab('market')">📊 MERCADO</button>
        <button class="tab-btn" onclick="switchTab('chat')">🤖 IA MERY</button>
        <button class="tab-btn" onclick="switchTab('options')">⚙️ OPCIONES</button>
    </nav>

    <div id="total-bal" style="color:var(--up); font-family:'JetBrains Mono'; font-weight:700;">$12,500.00</div>
</header>

<main class="content-container">
    
    <section id="market" class="panel active">
        <h2 style="margin-top:0">Live Market Watch</h2>
        <div id="market-list"></div>
    </section>

    <section id="chat" class="panel">
        <div id="chat-scroller">
            <div class="msg ia">
                <b>Hola, soy IA Mery.</b><br>
                Estoy lista para analizar cualquier activo o estrategia. Escribe abajo para comenzar.
            </div>
        </div>
        <div class="input-area">
            <div class="input-box">
                <input type="text" id="userInput" placeholder="Pregúntale algo a Mery..." onkeypress="if(event.key==='Enter') processMery()">
                <button style="background:none; border:none; color:var(--primary); cursor:pointer; font-size:20px;" onclick="processMery()">⚡</button>
            </div>
        </div>
    </section>

    <section id="options" class="panel">
        <h2>Configuración del Sistema</h2>
        <div style="max-width: 600px;">
            <div class="asset-card">
                <h4>Estado de Conexión</h4>
                <p>🟢 Servidor: Latencia 12ms</p>
                <p>🔵 API: Binance Streamer Activo</p>
            </div>
            <br>
            <div class="asset-card">
                <h4>Preferencias</h4>
                <label>Tema: <select style="background:#000; color:white; border:1px solid var(--border);"><option>Cyber Dark (Default)</option></select></label>
            </div>
        </div>
    </section>

</main>

<script>
    const assets = [
        { id: 'eurusdt', symbol: 'EUR/USD', p: 5 },
        { id: 'usdcjpy', symbol: 'USD/JPY', p: 3 },
        { id: 'btcusdt', symbol: 'BTC/USDT', p: 2 },
        { id: 'ethusdt', symbol: 'ETH/USDT', p: 2 },
        { id: 'solusdt', symbol: 'SOL/USDT', p: 2 },
        { id: 'bnbusdt', symbol: 'BNB/USDT', p: 2 }
    ];

    // Cambiar entre pestañas
    function switchTab(tabId) {
        document.querySelectorAll('.panel').forEach(p => p.classList.remove('active'));
        document.querySelectorAll('.tab-btn').forEach(b => b.classList.remove('active'));
        
        document.getElementById(tabId).classList.add('active');
        event.currentTarget.classList.add('active');
    }

    // Inicializar Mercado
    function initMarket() {
        const container = document.getElementById('market-list');
        assets.forEach(a => {
            container.innerHTML += `
                <div class="asset-card">
                    <div style="color:var(--primary); font-family:'JetBrains Mono'; font-weight:700;">${a.symbol}</div>
                    <div id="p-${a.id}" style="font-size:24px; font-weight:800; margin:10px 0;">0.00000</div>
                    <div id="c-${a.id}" style="font-weight:bold;">0.00%</div>
                </div>
            `;
        });
        startStreams();
    }

    function startStreams() {
        const streams = assets.map(a => `${a.id}@ticker`).join('/');
        const ws = new WebSocket(`wss://stream.binance.com:9443/ws/${streams}`);
        ws.onmessage = (e) => {
            const d = JSON.parse(e.data);
            const id = d.s.toLowerCase();
            const config = assets.find(a => a.id === id);
            if(!config) return;
            const price = parseFloat(d.c);
            const change = parseFloat(d.P);
            
            const elP = document.getElementById(`p-${id}`);
            const elC = document.getElementById(`c-${id}`);
            if(elP) {
                elP.innerText = price.toFixed(config.p);
                elC.innerText = (change >= 0 ? '▲ ' : '▼ ') + Math.abs(change).toFixed(2) + '%';
                elC.style.color = change >= 0 ? 'var(--up)' : 'var(--down)';
            }
        };
    }

    // Chat de IA Mery
    function processMery() {
        const input = document.getElementById('userInput');
        if(!input.value.trim()) return;
        
        addMsg(input.value, 'user');
        const query = input.value;
        input.value = "";

        setTimeout(() => {
            addMsg(`<b>IA Mery:</b> Analizando "${query}". Los datos de mercado sugieren alta volatilidad. He actualizado tu pestaña de Opciones con el nuevo reporte.`, 'ia');
        }, 800);
    }

    function addMsg(txt, type) {
        const s = document.getElementById('chat-scroller');
        const d = document.createElement('div');
        d.className = `msg ${type}`;
        d.innerHTML = txt;
        s.appendChild(d);
        s.parentNode.scrollTo({ top: s.scrollHeight, behavior: 'smooth' });
    }

    window.onload = initMarket;
</script>

</body>
</html>
