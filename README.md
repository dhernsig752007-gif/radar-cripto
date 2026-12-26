<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<meta name="mobile-web-app-capable" content="yes" />
<meta name="apple-mobile-web-app-capable" content="yes" />
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
<meta name="apple-mobile-web-app-title" content="Radar DEHS" />
<meta name="theme-color" content="#0b1120" />
<title>Radar Cripto Real-Time v67-completo — Creador DEHS · Toque Sincronizado</title>
<style>
:root{--bg-page:#0b1120;--bg-card:#111827;--bg-soft:#1e293b;--text-main:#f8fafc;--text-muted:#94a3b8;--border:#334155;--primary:#3b82f6;--green:#22c55e;--green-bg:rgba(34,197,94,.12);--red:#ef4444;--red-bg:rgba(239,68,68,.12);--amber:#f59e0b;--amber-bg:rgba(245,158,11,.14);--radius-lg:16px;--radius-md:12px;--radius-sm:8px}
.copy-limit-banner{display:none;background:rgba(239,68,68,.14);border:1px solid rgba(239,68,68,.45);color:#fca5a5;border-radius:var(--radius-sm);padding:8px 12px;font-size:12px;font-weight:700;margin-bottom:12px}
.copy-limit-banner.show{display:block}
.creator-footer{text-align:center;font-size:12px;color:var(--text-muted);padding:10px 0 4px;font-weight:700}
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",Roboto,Inter,Arial,sans-serif;background:var(--bg-page);color:var(--text-main);line-height:1.45;padding:14px}
.app-container{max-width:1080px;margin:0 auto;display:flex;flex-direction:column;gap:14px}
.card{background:var(--bg-card);border:1px solid var(--border);border-radius:var(--radius-lg);padding:18px}
.card-header{display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:10px;margin-bottom:14px}
.card-title{font-size:13px;font-weight:800;letter-spacing:.04em;text-transform:uppercase}
.pill{display:inline-flex;align-items:center;gap:6px;font-size:12px;font-weight:700;padding:5px 11px;border-radius:999px;background:var(--bg-soft);border:1px solid var(--border)}
.pill-live{background:var(--green-bg);border-color:rgba(34,197,94,.45);color:#86efac}
.pill-warn{background:var(--amber-bg);border-color:rgba(245,158,11,.45);color:#fcd34d}
.pill-err{background:var(--red-bg);border-color:rgba(239,68,68,.45);color:#fca5a5}
.pill-fut{background:rgba(59,130,246,.16);border-color:rgba(59,130,246,.5);color:#93c5fd}
.market-toggle-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:10px;margin-bottom:14px}
.mkt-btn{background:var(--bg-soft);border:1.5px solid var(--border);border-radius:var(--radius-md);padding:12px 14px;color:var(--text-main);text-align:left;cursor:pointer;display:flex;justify-content:space-between;align-items:center;gap:10px}
.mkt-btn.active-spot{background:rgba(34,197,94,.14);border-color:#22c55e}
.mkt-btn.active-futures{background:rgba(59,130,246,.16);border-color:#3b82f6}
.mkt-btn .m-title{font-size:14px;font-weight:900;display:block}
.mkt-btn .m-sub{font-size:11px;color:var(--text-muted);display:block;margin-top:2px}
.controls-grid-6{display:grid;grid-template-columns:repeat(6,1fr);gap:10px;margin-bottom:12px}
.controls-grid-7{grid-template-columns:repeat(7,1fr)}
.field label{display:block;font-size:11px;font-weight:700;text-transform:uppercase;color:var(--text-muted);margin-bottom:5px}
.field input,.field select{width:100%;height:40px;border-radius:var(--radius-sm);border:1px solid var(--border);background:var(--bg-soft);color:var(--text-main);padding:0 10px;font-size:13px;font-weight:600}
.field input:disabled{opacity:.55;cursor:not-allowed}
.chips-row{display:flex;flex-wrap:wrap;gap:8px;margin-bottom:12px}
.chip{border:1px solid var(--border);background:var(--bg-soft);color:var(--text-main);font-size:12px;font-weight:700;padding:6px 12px;border-radius:999px;cursor:pointer}
.chip.active{background:var(--primary);border-color:var(--primary);color:#fff}
.add-pair-row{display:flex;gap:8px;margin-bottom:12px;flex-wrap:wrap}
.add-pair-row input{flex:1;min-width:200px;height:40px;border-radius:var(--radius-sm);border:1px solid var(--border);background:var(--bg-soft);color:var(--text-main);padding:0 12px;font-size:13px}
.btn-row{display:flex;flex-wrap:wrap;gap:8px;margin-bottom:14px}
.btn{height:40px;padding:0 14px;border-radius:var(--radius-sm);border:none;font-size:12px;font-weight:800;cursor:pointer;display:inline-flex;align-items:center;gap:6px}
.btn-primary{background:var(--primary);color:#fff}
.btn-amber{background:var(--amber);color:#0f172a}
.btn-soft{background:var(--bg-soft);color:var(--text-main);border:1px solid var(--border)}
.ticker-strip{display:grid;grid-template-columns:repeat(5,1fr);gap:10px;background:var(--bg-soft);border:1px solid var(--border);border-radius:var(--radius-md);padding:12px;margin-bottom:14px}
.t-item .k{font-size:10px;text-transform:uppercase;color:var(--text-muted);font-weight:700}
.t-item .v{font-size:16px;font-weight:900;margin-top:2px}
.t-item .s{font-size:11px;color:var(--text-muted);margin-top:2px}
.pie-decision-grid{display:grid;grid-template-columns:340px 1fr;gap:14px;align-items:stretch;margin-bottom:14px}
.pie-box{background:var(--bg-soft);border:1px solid var(--border);border-radius:var(--radius-md);padding:14px;display:flex;flex-direction:column;align-items:center;justify-content:center}
.pie-legend{width:100%;display:grid;grid-template-columns:repeat(3,1fr);gap:6px;margin-top:10px;font-size:11px}
.pie-leg-item{background:var(--bg-card);border:1px solid var(--border);border-radius:8px;padding:6px 8px;text-align:center}
.decision-side{background:var(--bg-soft);border:1px solid var(--border);border-radius:var(--radius-md);padding:14px;display:flex;flex-direction:column;justify-content:space-between;gap:10px}
.entry-banner{padding:12px 14px;border-radius:var(--radius-sm);border:1px solid var(--border);background:var(--bg-card)}
.ema-trend-card{background:var(--bg-card);border:1px solid var(--border);border-radius:var(--radius-sm);padding:12px}
.ema-trend-top{display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:8px;margin-bottom:6px}
.structure-grid-3{display:grid;grid-template-columns:repeat(3,1fr);gap:10px;margin-bottom:14px}
.struct-card{background:var(--bg-soft);border:1px solid var(--border);border-radius:var(--radius-md);padding:12px}
.struct-top{display:flex;justify-content:space-between;align-items:center;gap:8px;margin-bottom:6px}
.struct-title{font-size:11px;font-weight:800;text-transform:uppercase;color:#93c5fd}
.struct-val{font-size:14px;font-weight:900;color:#f8fafc;margin-bottom:4px}
.struct-sub{font-size:11px;color:#cbd5e1;line-height:1.4}
@media (max-width:860px){.structure-grid-3{grid-template-columns:1fr}}
.levels-grid-5{display:grid;grid-template-columns:repeat(5,1fr);gap:8px;margin-bottom:14px}
.lvl-card{background:var(--bg-soft);border:1px solid var(--border);border-radius:var(--radius-sm);padding:10px}
.lvl-card .lbl{font-size:10px;font-weight:800;text-transform:uppercase;color:var(--text-muted)}
.lvl-card .val{font-size:14px;font-weight:900;margin-top:3px}
.lvl-card .sub{font-size:11px;color:var(--text-muted);margin-top:3px}
.lvl-card .gain{font-size:11px;font-weight:800;margin-top:2px;color:#86efac}
.lvl-card.entry{border-color:#60a5fa}.lvl-card.entry .val{color:#93c5fd}
.lvl-card.sl{border-color:#f87171}.lvl-card.sl .val{color:#fca5a5}.lvl-card.sl .gain{color:#fca5a5}
.lvl-card.tp{border-color:#4ade80}.lvl-card.tp .val{color:#86efac}
.profit-summary-box{background:rgba(15,23,42,.75);border:1px solid var(--border);border-radius:var(--radius-md);padding:12px 14px;margin-bottom:14px;display:grid;grid-template-columns:repeat(4,1fr);gap:10px}
.ps-item .k{font-size:10px;text-transform:uppercase;color:var(--text-muted);font-weight:700}
.ps-item .v{font-size:16px;font-weight:900;margin-top:2px}
.ai-box{margin-top:10px;border-radius:var(--radius-md);border:1px solid var(--border);background:var(--bg-soft);padding:14px}
.ai-cols{display:grid;grid-template-columns:repeat(2,1fr);gap:10px;margin-top:10px}
.ai-col{background:var(--bg-card);border:1px solid var(--border);border-radius:var(--radius-sm);padding:10px}
.ai-col h4{font-size:11px;text-transform:uppercase;margin-bottom:6px}
.ai-col ul{padding-left:16px;font-size:12px;display:flex;flex-direction:column;gap:5px}
.chart-wrap{background:#060b14;border:1px solid var(--border);border-radius:var(--radius-md);padding:8px}
canvas.kline{width:100%;height:320px;display:block}
.table-wrap{overflow-x:auto}
table{width:100%;border-collapse:collapse;font-size:12px}
th,td{padding:8px;text-align:left;border-bottom:1px solid var(--border);white-space:nowrap}
th{font-size:10px;text-transform:uppercase;color:var(--text-muted);background:var(--bg-soft)}
@media (max-width:960px){.controls-grid-6{grid-template-columns:repeat(3,1fr)}.controls-grid-7{grid-template-columns:repeat(3,1fr)}.pie-decision-grid{grid-template-columns:1fr}}
@media (max-width:860px){.market-toggle-grid{grid-template-columns:1fr}.controls-grid-6,.controls-grid-7,.ticker-strip,.profit-summary-box,.levels-grid-5{grid-template-columns:repeat(2,1fr)}.ai-cols{grid-template-columns:1fr}}
</style>
</head>
<body>
<div class="app-container">
<section class="card">
<div class="card-header">
<span class="card-title">Radar Cripto Tiempo Real v67-completo — Creador DEHS · Toque Sincronizado</span>
<div style="display:flex;gap:8px;align-items:center;flex-wrap:wrap;">
<span class="pill pill-fut">Creador DEHS</span>
<span class="pill pill-warn" id="wsStatusPill">Conectando...</span>
</div>
</div>
<div class="copy-limit-banner" id="copyLimitBanner"></div>
<div class="market-toggle-grid">
<button class="mkt-btn" id="btnModeSpot" type="button"><div><span class="m-title">Opción 1: Binance Spot (1x)</span><span class="m-sub">Feed api.binance.com · Compra directa sin apalancamiento</span></div><span class="pill pill-live">SPOT</span></button>
<button class="mkt-btn active-futures" id="btnModeFutures" type="button"><div><span class="m-title">Opción 2: Binance Futuros USDT-M (1x – 125x)</span><span class="m-sub">Feed fapi.binance.com · Contratos perpetuos Long / Short</span></div><span class="pill pill-fut">FUTUROS</span></button>
</div>
<div class="controls-grid-6 controls-grid-7">
<div class="field"><label for="styleSelect">Estilo Operativo</label><select id="styleSelect"><option value="scalping">Scalping</option><option value="intraday" selected>Intradía</option><option value="swing">Swing</option><option value="breakout">Roturas</option></select></div>
<div class="field"><label for="symbolSelect">Par</label><select id="symbolSelect"><option value="BTCUSDT" selected>BTCUSDT</option><option value="ETHUSDT">ETHUSDT</option><option value="SOLUSDT">SOLUSDT</option><option value="NEARUSDT">NEARUSDT</option><option value="AVAXUSDT">AVAXUSDT</option><option value="BNBUSDT">BNBUSDT</option></select></div>
<div class="field"><label for="intervalSelect">Temporalidad</label><select id="intervalSelect"><option value="1m">1m</option><option value="5m" selected>5m</option><option value="15m">15m</option><option value="1h">1h</option><option value="4h">4h</option></select></div>
<div class="field"><label for="emaLongPeriodSelect">EMA Filtro Tendencia</label><select id="emaLongPeriodSelect"><option value="100">EMA 100</option><option value="200" selected>EMA 200</option></select></div>
<div class="field"><label for="investInput">Valor a Invertir ($)</label><input id="investInput" type="number" value="100" min="1" step="1" /></div>
<div class="field"><label for="leverageInput">Apalancamiento (x)</label><input id="leverageInput" type="number" value="5" min="1" max="125" step="1" inputmode="numeric" /></div>
<div class="field"><label for="riskInput">Riesgo Máx. (%)</label><input id="riskInput" type="number" value="2.0" min="0.1" max="100" step="0.1" /></div>
</div>
<div class="chips-row" id="pairChips"></div>
<div class="add-pair-row">
<input id="pairSearchInput" type="text" placeholder="🔍 Buscar par (ej. BTC, SOL, NEAR, AVAX, SUI, XRP...)" />
<input id="customPairInput" type="text" placeholder="Agregar par extra USDT (ej. EDGEUSDT, RLCUSDT, PEPEUSDT)" />
<button class="btn btn-soft" id="addPairBtn" type="button">+ Agregar Par</button>
</div>
<div class="btn-row">
<button class="btn btn-primary" id="screenOffModeBtn" type="button" style="background:#0284c7;">🌙 Pantalla Apagada / Segundo Plano: ACTIVADO</button>
<button class="btn btn-primary" id="audioAlertToggleBtn" type="button" style="background:#16a34a;">🔊 Alertas de Audio y Voz: ACTIVAS</button>
<button class="btn btn-soft" id="testAudioBtn" type="button">🔔 Probar Audio</button>
<select class="btn btn-soft" id="alertSensitivitySelect" aria-label="Sensibilidad de Alertas" style="height:40px;">
<option value="strict">Sensibilidad: Estricto</option>
<option value="balanced">Sensibilidad: Moderado</option>
<option value="sensitive" selected>Sensibilidad: Alta</option>
</select>
<button class="btn btn-primary" id="requirementModeBtn" type="button" style="background:#0f766e;">🎯 Exigencia: Estándar (4/5 + IA ≥68)</button>
<button class="btn btn-amber" id="oppositionBtn" type="button">Oposición en Tiempo Real (Validar si Conviene)</button>
<button class="btn btn-soft" id="reconnectBtn" type="button">Reconectar Stream Real</button>
<button class="btn btn-primary" id="llmBtn" type="button" style="background:#7c3aed;">🤖 Análisis IA (par actual)</button>
<button class="btn btn-soft" id="llmAutoBtn" type="button">🤖 IA automática: APAGADA</button>
<button class="btn btn-soft" id="watchlistOnlyBtn" type="button">⭐ Solo Seguimiento: NO</button>
<button class="btn btn-soft" id="toggleCurrentWatchBtn" type="button">☆ Seguir Par Actual</button>
<button class="btn btn-primary" id="shareWaCurrentBtn" type="button" style="background:#16a34a;">📲 WhatsApp (Par Actual)</button>
<span class="pill pill-warn" id="no80GuardPill">🛡️ Sin alertas en 80%: ACTIVO</span>
</div>
<div id="alertDiagBar" style="font-size:11px;color:#94a3b8;background:var(--bg-soft);border:1px solid var(--border);border-radius:8px;padding:8px 12px;margin-bottom:8px;">Diagnóstico de señales: esperando ticks del stream...</div>
<div id="voiceSpeechStatusBar" style="font-size:12px;color:#e2e8f0;background:rgba(30,41,59,.85);border:1px solid #475569;border-radius:8px;padding:8px 12px;margin-bottom:12px;display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:8px;">
<span id="voiceLastSpokenText">Voz: lista para anunciar el mejor par para entrar.</span>
<span id="voiceEngineInfo" style="font-size:11px;color:#93c5fd;">TTS: verificando...</span>
</div>
<div id="entryTimingBanner" style="margin-bottom:12px;padding:12px 15px;border-radius:12px;border:1.5px solid #38bdf8;background:rgba(15,23,42,.92);color:#f8fafc;display:flex;flex-direction:column;gap:7px;"><div style="display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:8px;"><strong id="entryTimingTitle" style="font-size:14px;letter-spacing:.02em;">⏱️ TIMING DE ENTRADA: EVALUANDO...</strong><span class="pill" id="entryTimingPill">ESTADO</span></div><div id="entryTimingDetail" style="font-size:12px;color:#cbd5e1;">Calculando si es momento de entrar, si ya pasó el momento o si conviene esperar.</div><div style="display:flex;flex-wrap:wrap;gap:6px;align-items:center;padding-top:4px;border-top:1px solid rgba(51,65,85,.7);"><button class="btn btn-primary" id="bannerScanNowBtn" type="button" style="height:28px;padding:0 10px;font-size:11px;background:#16a34a;">⚡ Escanear 4/5 y 5/5</button><button class="btn btn-soft" id="bannerAutoScanBtn" type="button" style="height:28px;padding:0 10px;font-size:11px;border-color:#38bdf8;color:#7dd3fc;">🔄 Análisis Permanente: OFF</button><span id="bannerScanStatus" style="font-size:11px;color:#94a3b8;">Toca para escanear o activar ciclo cada 45s.</span></div><div id="entryTimingMatches45" style="font-size:11px;color:#e2e8f0;display:flex;flex-wrap:wrap;gap:5px;align-items:center;"><span style="color:#94a3b8;">Pares 4/5 y 5/5: esperando primer escaneo...</span></div></div>
<div id="doubleConfirmBanner" style="display:none;margin-bottom:14px;padding:14px 16px;border-radius:12px;border:2px solid #22c55e;background:rgba(22,163,74,.18);color:#f8fafc;box-shadow:0 0 24px rgba(34,197,94,.28);">
  <div style="display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:8px;">
    <strong id="dcBannerTitle" style="font-size:16px;letter-spacing:.02em;">✅ DOBLE CONFIRMACIÓN LISTA: SCRIPT + IA</strong>
    <span class="pill pill-live" id="dcBannerBadge">LISTA PARA ENTRAR</span>
  </div>
  <div id="dcBannerDetail" style="font-size:13px;margin-top:6px;color:#dcfce7;font-weight:700;"></div>
</div>
<div class="ticker-strip">
<div class="t-item"><div class="k" id="rtMarketLabel">Precio Real (Futuros)</div><div class="v" id="rtPrice">Cargando...</div><div class="s" id="rtChange24h">Var 24h: --</div></div>
<div class="t-item"><div class="k">Valor a Invertir</div><div class="v" id="sumInvest">$100.00</div><div class="s">Margen / Capital</div></div>
<div class="t-item"><div class="k">Apalancamiento</div><div class="v" id="sumLev">10x</div><div class="s" id="sumNotional">Posición: $1,000.00</div></div>
<div class="t-item"><div class="k" id="rtEmaLongLabel">EMA 200 Real</div><div class="v" id="rtEmaLongVal">--</div><div class="s" id="rtEmaLongPos">Posición vs EMA: --</div></div>
<div class="t-item"><div class="k">Último Tick Real</div><div class="v" id="rtClock">--:--:--</div><div class="s" id="rtFeedTag">fstream.binance.com</div></div>
</div>
<div class="structure-grid-3">
<div class="struct-card"><div class="struct-top"><span class="struct-title">Doble Techo (M)</span><span class="pill" id="dtBadge">ANALIZANDO</span></div><div class="struct-val" id="dtVal">--</div><div class="struct-sub" id="dtSub">Calculando picos locales y línea de cuello...</div></div>
<div class="struct-card"><div class="struct-top"><span class="struct-title">Resistencia Clave</span><span class="pill" id="resBadge">ANALIZANDO</span></div><div class="struct-val" id="resVal">--</div><div class="struct-sub" id="resSub">Detectando rechazos y toques en techo...</div></div>
<div class="struct-card"><div class="struct-top"><span class="struct-title">Acumulación / Wyckoff</span><span class="pill" id="accBadge">ANALIZANDO</span></div><div class="struct-val" id="accVal">--</div><div class="struct-sub" id="accSub">Midiendo compresión de rango, OBV y absorciones...</div></div>
</div>
<div class="pie-decision-grid">
<div class="pie-box">
<div style="font-size:11px;font-weight:800;text-transform:uppercase;color:var(--text-muted);margin-bottom:8px;text-align:center;">Gráfico de Pastel — Qué Entrada Tomar</div>
<canvas id="entryPieCanvas" width="220" height="220"></canvas>
<div class="pie-legend">
<div class="pie-leg-item"><div style="color:#86efac;font-weight:800;">LONG</div><div id="pieLongPct" style="font-weight:900;">--%</div></div>
<div class="pie-leg-item"><div style="color:#fca5a5;font-weight:800;">SHORT</div><div id="pieShortPct" style="font-weight:900;">--%</div></div>
<div class="pie-leg-item"><div style="color:#fcd34d;font-weight:800;">ESPERAR</div><div id="pieWaitPct" style="font-weight:900;">--%</div></div>
</div>
</div>
<div class="decision-side">
<div class="entry-banner" id="entryDecisionBanner">
<div style="display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:8px;"><span class="pill pill-live" id="entryActionBadge">ENTRADA SUGERIDA: --</span><span class="pill" id="entryConfidencePill">Fuerza: --%</span></div>
<div style="font-size:16px;font-weight:900;margin-top:8px;" id="entryActionTitle">Calculando entrada visual...</div>
<p style="font-size:12px;color:#cbd5e1;margin-top:4px;" id="entryActionReason"></p>
</div>
<div class="ema-trend-card">
<div class="ema-trend-top"><strong style="font-size:12px;text-transform:uppercase;color:#93c5fd;" id="emaOpinionTitle">Opinión de EMA 200</strong><span class="pill" id="emaBiasPill">Tendencia: --</span></div>
<p style="font-size:12px;color:#e2e8f0;" id="emaOpinion
  
