# Banthropic (BANTHROPIC) — dossier

🎴 Memecoin en Solana (lanzada en pump.fun, migrada a pumpswap) · precio $0,002073 · liquidez $99.508 · mcap $2.072.921 (al detectar)  
Detectado el 22/12/2026 03:04 UTC por: WS score alto, MCap > $1M, Volumen masivo (score 80, scorer 7.2.1)  
Cómo adquirirlo: Phantom → Jupiter · slippage 5%  
Ventana de la señal: hasta el 24/12/2026 03:04 UTC (< 48 h) · vigente: quedan 48,0 h  
Material educativo y documentación del método. No es asesoría financiera.  

---

## 🛒 1. Cómo adquirir BANTHROPIC

Estudio de cómo se adquiere BANTHROPIC, con los datos de su par.

**Ruta en Solana:** Phantom (https://phantom.app) o Solflare (https://solflare.com) → fondear con SOL o USDC → Jupiter (https://jup.ag) · alternativas: Raydium (https://raydium.io), Orca (https://www.orca.so)

La liquidez principal está en **pumpswap**; un agregador como Jupiter enruta la orden hacia ese pool.

Ruta por exchange centralizado: no cotiza en Binance ni en Coinbase (consulta 22/12/2026 03:04 UTC; CoinGecko sin ficha para este contrato).

### 1.1 Estudio de liquidez del par

| Momento | Pool principal | Liquidez (L) | Slippage sugerido | Impacto $100 | Impacto $1.000 | Impacto $10.000 | Orden con prima 1% | Orden con prima 3% |
|---|---|---|---|---|---|---|---|---|
| al detectar · 22/12/2026 03:04 UTC | pumpswap `H6R7SCi…UPqt` | $99.508 | 5% | 0,201% | 2,010% | 20,099% | $498 | $1.493 |
| consulta 22/12/2026 03:04 UTC | pumpswap `H6R7SCi…UPqt` | $99.508 | 5% | 0,201% | 2,010% | 20,099% | $498 | $1.493 |

Modelo: pool de producto constante sin comisiones, con la mitad de L del lado cotizado. La prima del precio promedio de ejecución sobre el spot es **2Δ/L**; el tamaño con prima x es **Δ = x·L/2**. Un agregador puede repartir la orden entre pools. Sin L conocida (bonding curve), el monto exacto lo muestra el DEX. Slippage por tramo de L [H, doc 24 §1.2].

### 1.2 Pasos

1. Instalar la wallet: Phantom (https://phantom.app) o Solflare (https://solflare.com)
2. Fondearla con SOL o USDC, comprados en Binance, Coinbase o Kraken y enviados a la dirección de la wallet. Dejar un resto de SOL para las comisiones de red
3. Conectar la wallet a Jupiter (https://jup.ag); la liquidez principal está en pumpswap
4. Pegar el mint y verificar que coincide carácter por carácter: `A18VntAwxRJnEoa4mgwoBxFrLcnBmL3WHZcpB5Zspump`
5. Configurar el slippage: 5% (liquidez $99.508, consulta 22/12/2026 03:04 UTC)
6. Verificar el contrato en Solscan (https://solscan.io/token/A18VntAwxRJnEoa4mgwoBxFrLcnBmL3WHZcpB5Zspump) y el par en DexScreener (https://dexscreener.com/solana/H6R7SCiasX8j79AVCy3sLK7PnWvjnSN889qZhVoQUPqt); mint authority / freeze authority: revocada / revocada · holders 15.971 · top-10 10,55% (consulta 22/12/2026 03:04 UTC)
7. Ejecutar el swap
8. Confirmar la transacción en Solscan. Si el token no aparece en la wallet, agregarlo pegando el mint

### 1.3 Verificación previa

- Contrato en Solscan: https://solscan.io/token/A18VntAwxRJnEoa4mgwoBxFrLcnBmL3WHZcpB5Zspump
- Par en DexScreener: https://dexscreener.com/solana/H6R7SCiasX8j79AVCy3sLK7PnWvjnSN889qZhVoQUPqt
- Página del lanzamiento (pump.fun): https://pump.fun/coin/A18VntAwxRJnEoa4mgwoBxFrLcnBmL3WHZcpB5Zspump
- Datos para comparar: mint authority / freeze authority: revocada / revocada · holders 15.971 · top-10 10,55% (consulta 22/12/2026 03:04 UTC)
- [P] enlaces de swap con el par precargado: pendientes de verificación manual de Dirección (doc 24 §1.5); hasta entonces, sitio oficial + mint para pegar

---

## 📊 2. Identificación del activo

| Campo | Valor | Fuente / momento |
|---|---|---|
| Nombre / symbol | Banthropic / BANTHROPIC | registro de la detección (trending) |
| Mint / contrato | `A18VntAwxRJnEoa4mgwoBxFrLcnBmL3WHZcpB5Zspump` | registro de la detección |
| Chain / DEX / par | Solana / pumpswap / `H6R7SCiasX8j79AVCy3sLK7PnWvjnSN889qZhVoQUPqt` | DexScreener, al detectar (3 par(es) en la consulta 22/12/2026 03:04 UTC) |
| Deployer | `4MUizXRtKDg2cNaLnVX4pfWaqhcMiYqh4BW7Gsggjzhe` | RugCheck `creator` |
| Par creado | 20/12/2026 23:15 UTC | DexScreener `pairCreatedAt` |
| Edad del par al detectar / al alertar / ahora | 27,8 h / 27,8 h / 27,8 h | cálculo con `pairCreatedAt` |
| Mint / freeze authority | revocada / revocada | RugCheck y GoPlus, consulta 22/12/2026 03:04 UTC |
| Holders / top-10 | 15.971 / 10,55% | RugCheck `totalHolders` y suma de `topHolders[:10].pct`, consulta 22/12/2026 03:04 UTC |
| Holders efectivos del top-10 | 8,4 | (Σp)² / Σp² sobre el top-10 de RugCheck: 10 = los diez con el mismo peso; 1 = uno concentra todo |
| Liquidez bloqueada | pump_fun_amm 100% | RugCheck `markets[].lp.lpLockedPct`, consulta 22/12/2026 03:04 UTC |
| Etiquetas de RugCheck | «High holder correlation» | RugCheck `risks[].name` (texto de la fuente), consulta 22/12/2026 03:04 UTC |
| Links | DexScreener: https://dexscreener.com/solana/H6R7SCiasX8j79AVCy3sLK7PnWvjnSN889qZhVoQUPqt · Solscan: https://solscan.io/token/A18VntAwxRJnEoa4mgwoBxFrLcnBmL3WHZcpB5Zspump · pump.fun: https://pump.fun/coin/A18VntAwxRJnEoa4mgwoBxFrLcnBmL3WHZcpB5Zspump · web: https://banthropic.online · twitter: https://x.com/banthropicz | consulta 22/12/2026 03:04 UTC |

---

## 🧬 3. Naturaleza del activo

- **Tipo:** Memecoin (grupo a: memecoins micro-cap, doc 23) · origen: lanzada en pump.fun, migrada a pumpswap
- **Categoría / narrativa:** n/d (CoinGecko sin ficha para este contrato; sin narrativa en el registro curado)
- **Qué promete / qué representa:** sin descripción publicada (RugCheck `fileMeta.description` (metadata del token), consulta 22/12/2026 03:04 UTC)
- **Historia:**
  - Par creado el 20/12/2026 23:15 UTC (DexScreener `pairCreatedAt`).
  - Detectado el 22/12/2026 03:04 UTC, con el par a 27,8 h de creado: precio $0,002073, mcap $2.072.921, liquidez $99.508.
  - Velas de 1 h de GeckoTerminal (28, desde 20/12/2026 23:00 UTC): apertura $0,00008145 · máximo $0,003254 (22/12/2026 02:00 UTC) · mínimo $0,00008145 (20/12/2026 23:00 UTC) · último cierre $0,002094.
  - En la consulta 22/12/2026 03:04 UTC: precio $0,002073, liquidez $99.508, FDV $2.072.921.

---

## 🔬 4. Método científico aplicado

**Score:** suma de componentes de `script_82.score_token`, recortada a 0–100. Registrado con el scorer **7.2.1**; vigente: **7.2.1**. Tabla de componentes: Anexo C del doc 24.

**Datos de entrada** (DexScreener vía script_82, al detectar: 22/12/2026 03:04 UTC):

| Dato | Valor |
|---|---|
| Precio | $0,002073 |
| Liquidez | $99.508 |
| MCap | $2.072.921 |
| Volumen 24 h | $2.965.946 |
| Cambio 24 h | +650% |
| Cambio m5 / h1 | +2,7% / +51,6% |
| Volumen m5 / h1 | $9.337 / $395.005 |
| Trades m5 (compras / ventas) | 741 / 562 |
| Edad del par | 27,8 h |
| Score del feed (WS) | 69 |

**Probabilidades** (definiciones del doc 19; IC90 de Wilson):

- Scorer 7.2.1: **en validación** (veredicto con n ≥ 20 primarias resueltas). En sombra hasta ahora: primaria 1/2 (50,0%, IC90 12,1%–87,9%) · secundaria 0/2 resueltas (shadow_monitor.json).

Histórico (legado v7.1, score ≥ 56 (docs 19 §4.2 y 21)):

| Métrica (histórico) | k/n | Tasa | IC90 |
|---|---|---|---|
| Primaria: tocar +20% antes de caer −30% (≤ 48 h) | 21/35 | 60,0% | 46,1%–72,4% |
| Secundaria: cierre ≥ +20% a las 48 h | 3/35 | 8,6% | 3,5%–19,6% |
| Después de tocar +20%, llegar a ≤ −99% (≤ 48 h) | 16/21 | 76,2% | 58,5%–87,9% |

**IC90 de Wilson** (z = 1,645): p̂ = k/n · centro = (p̂ + z²/2n)/(1 + z²/n) · radio = z·√(p̂(1−p̂)/n + z²/4n²)/(1 + z²/n).
**Métrica dual:** velas de 15 min de GeckoTerminal del mismo pool, orden intra-vela conservador open → low → high → close; si una vela toca −30% y +20%, cuenta primero la caída.
**Estudio de liquidez:** prima de ejecución = 2Δ/L (sección 1.1).

---

## 🎯 5. Fundamento de la detección

Desglose reconstruido desde los motivos registrados; suma 80 = score registrado 80 [V].

| Componente | Condición | Valor observado | Puntos |
|---|---|---|---|
| Score del feed | score WS × 0,3 | WS 69 × 0,3 | +20,7 |
| MCap | ≥ $1M | $2.072.921 | +25 |
| Volumen 24 h | ≥ $1M | $2.965.946 | +20 |
| Buy pressure m5 | > 55% (par maduro) | 57% | +15 |
| Momentum | m5 > 0 y h1 > 0 (par maduro) | m5 +2,7% · h1 +51,6% | +20 |
| Volumen m5 | > $1K (par maduro) | $9.337 | +10 |
| Par viejo | edad > 24 h | edad 27,8 h | -50 |
| Liquidez | ≥ $50K | $99.508 | +10 |
| Cambio 24 h | ≥ +50% | +650% | +10 |
| Sobrecompra | cambio 24 h > 500% con liq/mcap ≥ 3% | +650% · liq/mcap 4,8% | +0 |
| **Total** | recortado a 0–100 |  | **80** |

**Recalculado con el scorer vigente 7.2.1** sobre los mismos datos (reloj fijado en 2026-12-22T03:04:30+00:00, sin estado previo): **80** · motivos: WS score alto, MCap > $1M, Volumen masivo, Buy pressure >55%, Momentum corto+medio positivo, Volumen activo m5 (>$1K), Par >24h, no nativo pump.fun, Liquidez decente, Pump 24h, SOBRECOMPRA MEDIA (>500%) + liq/mcap=4.8% >=3% (sin penalización).

**Población** (scorer 7.2.1, 02_Analisis/shadow_v4/_accumulated.json): 140 de 48.689 tokens analizados (0,29%) quedan ≥ 56. Con score 80, este activo queda en el percentil 99,8 de esa población.
**Baseline de la primaria:** 10,5% (tasa de la población sin filtro, doc 22 §1.1).

---

## ⏱️ 6. Vigencia estimada

- **Ventana operativa:** < 48 h desde 22/12/2026 03:04 UTC, hasta 24/12/2026 03:04 UTC · vigente: quedan 48,0 h.
- **Aceleración al detectar:** cambio m5 +2,7% · h1 +51,6% · h24 +650% · volumen m5/h1 0,02 · edad del par 27,8 h.
- **Precio de entrada** (alerta): $0,002073.
- **Consulta 22/12/2026 03:04 UTC:** $0,002073 (+0,0% vs la entrada).
- **Métrica dual de este activo:** n/d (sin consulta de velas).
- **Duración histórica de eventos similares** (aciertos primarios del legado v7.1, n = 38 de 75 con velas, medianas): máximo +113% · mínimo posterior -99,6% · último precio a 48 h -99,5%.

---

## 📚 7. Fuentes verificables

- **Registro de la detección:** `02_Analisis/alerts/alert_A18VntAwxRJnEoa4mgwoBxFrLcnBmL3WHZcpB5Zspump_2026-12-22_030441.json` · blob `c59365c13e94d6413a76b06528707b60203f42d6` · commit pendiente (archivo sin commitear)
- **Archivo de la corrida:** `01_Datos_Crudos/final_detection/detection_2026-12-22_025928.json` · blob `cda0677639a1876477c7358a968c1594645e5c0e` · commit pendiente (archivo sin commitear)
- **Alerta:** `02_Analisis/alerts/_all_alerts.json`, timestamp `2026-12-22_030441`, status `active_tracking`.
- **Consultas:**
  - DexScreener (vía script_82): https://api.dexscreener.com/latest/dex/tokens/A18VntAwxRJnEoa4mgwoBxFrLcnBmL3WHZcpB5Zspump · registro · 22/12/2026 03:04 UTC
  - DexScreener: https://api.dexscreener.com/latest/dex/tokens/A18VntAwxRJnEoa4mgwoBxFrLcnBmL3WHZcpB5Zspump · HTTP 200 · 22/12/2026 03:04 UTC
  - RugCheck: https://api.rugcheck.xyz/v1/tokens/A18VntAwxRJnEoa4mgwoBxFrLcnBmL3WHZcpB5Zspump/report · HTTP 200 · 22/12/2026 03:04 UTC
  - GoPlus: https://api.gopluslabs.io/api/v1/solana/token_security?contract_addresses=A18VntAwxRJnEoa4mgwoBxFrLcnBmL3WHZcpB5Zspump · HTTP 200 · 22/12/2026 03:04 UTC
  - GeckoTerminal (velas 1 h): https://api.geckoterminal.com/api/v2/networks/solana/pools/H6R7SCiasX8j79AVCy3sLK7PnWvjnSN889qZhVoQUPqt/ohlcv/hour?limit=1000 · HTTP 200 · 22/12/2026 03:04 UTC
  - CoinGecko (ficha por contrato): https://api.coingecko.com/api/v3/coins/solana/contract/A18VntAwxRJnEoa4mgwoBxFrLcnBmL3WHZcpB5Zspump · HTTP 404 · 22/12/2026 03:04 UTC
  - Binance (data-api): https://data-api.binance.vision/api/v3/exchangeInfo?symbol=BANTHROPICUSDT · HTTP 400 · 22/12/2026 03:04 UTC
  - Coinbase (API pública): https://api.exchange.coinbase.com/products/BANTHROPIC-USD · HTTP 404 · 22/12/2026 03:04 UTC
- **Consistencia entre fuentes** (diferencia relativa):
  - Liquidez DexScreener vs RugCheck: $99.508 vs $98.583 → 0,93%
  - Precio DexScreener vs último cierre 1 h de GeckoTerminal: $0,002073 vs $0,002094 → 1,02%
- **Auditar el score** (desde la raíz del repo; reloj fijado en el momento de la detección):

  ```bash
  python -c "import json,importlib.util as u;from unittest import mock;s=u.spec_from_file_location('s82','04_Config/scripts/script_82_final_detection.py');m=u.module_from_spec(s);s.loader.exec_module(m);d=json.load(open('02_Analisis/alerts/alert_A18VntAwxRJnEoa4mgwoBxFrLcnBmL3WHZcpB5Zspump_2026-12-22_030441.json',encoding='utf-8'));d=d.get('A18VntAwxRJnEoa4mgwoBxFrLcnBmL3WHZcpB5Zspump',d);p=mock.patch('time.time',return_value=1797908670);p.start();print(m.SCORING_VERSION,m.score_token(d['token'],d.get('dexscreener')))"
  ```

- **Regenerar este dossier:** `python 04_Config/scripts/script_113_dossier_builder.py --mint A18VntAwxRJnEoa4mgwoBxFrLcnBmL3WHZcpB5Zspump --chain solana --stdout`
- **Métrica dual de todas las alertas en sombra:** `python 04_Config/scripts/monitor_shadow.py`
- **Dossier:** versión 1.0 · armado 22/12/2026 03:04 UTC · modo live · huella de los datos de entrada (SHA-256 de `inputs` del .json): `ac7e40df8266652c…`
