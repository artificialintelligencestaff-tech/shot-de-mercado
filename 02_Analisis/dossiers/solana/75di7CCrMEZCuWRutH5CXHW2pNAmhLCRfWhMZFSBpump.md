# ぴょん (Pyon) — dossier

🎴 Memecoin en Solana (lanzada en pump.fun, migrada a pumpswap) · precio $0,0001320 · liquidez $25.238 · mcap $131.761 (al detectar)  
Detectado el 26/12/2026 14:25 UTC por: WS score alto, MCap > $100K, Volumen alto (score 100, scorer 7.2.1+early-0.2)  
Cómo adquirirlo: Phantom → Jupiter · slippage 10%  
Ventana de la señal: hasta el 28/12/2026 14:25 UTC (< 48 h) · vigente: quedan 43,4 h  
Material educativo y documentación del método. No es asesoría financiera.  

---

## 🛒 1. Cómo adquirir Pyon

Estudio de cómo se adquiere Pyon, con los datos de su par.

**Ruta en Solana:** Phantom (https://phantom.app) o Solflare (https://solflare.com) → fondear con SOL o USDC → Jupiter (https://jup.ag) · alternativas: Raydium (https://raydium.io), Orca (https://www.orca.so)

La liquidez principal está en **pumpswap**; un agregador como Jupiter enruta la orden hacia ese pool.

Ruta por exchange centralizado: no cotiza en Binance ni en Coinbase (consulta 26/12/2026 19:04 UTC; CoinGecko sin ficha para este contrato).

### 1.1 Estudio de liquidez del par

| Momento | Pool principal | Liquidez (L) | Slippage sugerido | Impacto $100 | Impacto $1.000 | Impacto $10.000 | Orden con prima 1% | Orden con prima 3% |
|---|---|---|---|---|---|---|---|---|
| al detectar · 26/12/2026 14:25 UTC | pumpswap `Ez1erCi…mu9m` | $25.238 | 10% | 0,792% | 7,925% | 79,247% | $126 | $379 |
| consulta 26/12/2026 19:03 UTC | pumpswap `Ez1erCi…mu9m` | $27.684 | 10% | 0,722% | 7,224% | 72,243% | $138 | $415 |

Modelo: pool de producto constante sin comisiones, con la mitad de L del lado cotizado. La prima del precio promedio de ejecución sobre el spot es **2Δ/L**; el tamaño con prima x es **Δ = x·L/2**. Un agregador puede repartir la orden entre pools. Sin L conocida (bonding curve), el monto exacto lo muestra el DEX. Slippage por tramo de L [H, doc 24 §1.2].

### 1.2 Pasos

1. Instalar la wallet: Phantom (https://phantom.app) o Solflare (https://solflare.com)
2. Fondearla con SOL o USDC, comprados en Binance, Coinbase o Kraken y enviados a la dirección de la wallet. Dejar un resto de SOL para las comisiones de red
3. Conectar la wallet a Jupiter (https://jup.ag); la liquidez principal está en pumpswap
4. Pegar el mint y verificar que coincide carácter por carácter: `75di7CCrMEZCuWRutH5CXHW2pNAmhLCRfWhMZFSBpump`
5. Configurar el slippage: 10% (liquidez $27.684, consulta 26/12/2026 19:03 UTC)
6. Verificar el contrato en Solscan (https://solscan.io/token/75di7CCrMEZCuWRutH5CXHW2pNAmhLCRfWhMZFSBpump) y el par en DexScreener (https://dexscreener.com/solana/Ez1erCioiqdBX7bKF6QhbDv3NL24gtCjKeABCt3smu9m); mint authority / freeze authority: revocada / revocada · holders 2.991 · top-10 29,63% (consulta 26/12/2026 19:03 UTC)
7. Ejecutar el swap
8. Confirmar la transacción en Solscan. Si el token no aparece en la wallet, agregarlo pegando el mint

### 1.3 Verificación previa

- Contrato en Solscan: https://solscan.io/token/75di7CCrMEZCuWRutH5CXHW2pNAmhLCRfWhMZFSBpump
- Par en DexScreener: https://dexscreener.com/solana/Ez1erCioiqdBX7bKF6QhbDv3NL24gtCjKeABCt3smu9m
- Página del lanzamiento (pump.fun): https://pump.fun/coin/75di7CCrMEZCuWRutH5CXHW2pNAmhLCRfWhMZFSBpump
- Datos para comparar: mint authority / freeze authority: revocada / revocada · holders 2.991 · top-10 29,63% (consulta 26/12/2026 19:03 UTC)
- [P] enlaces de swap con el par precargado: pendientes de verificación manual de Dirección (doc 24 §1.5); hasta entonces, sitio oficial + mint para pegar

---

## 📊 2. Identificación del activo

| Campo | Valor | Fuente / momento |
|---|---|---|
| Nombre / symbol | ぴょん / Pyon | registro de la detección (trending) |
| Mint / contrato | `75di7CCrMEZCuWRutH5CXHW2pNAmhLCRfWhMZFSBpump` | registro de la detección |
| Chain / DEX / par | Solana / pumpswap / `Ez1erCioiqdBX7bKF6QhbDv3NL24gtCjKeABCt3smu9m` | DexScreener, al detectar (10 par(es) en la consulta 26/12/2026 19:03 UTC) |
| Deployer | `86vJz6Ao1JTv87NXmASHsvaNsGVmFMLieG8zK9YhzBGN` | RugCheck `creator` |
| Par creado | 26/12/2026 01:16 UTC | DexScreener `pairCreatedAt` |
| Edad del par al detectar / al alertar / ahora | 13,1 h / 13,1 h / 17,8 h | cálculo con `pairCreatedAt` |
| Mint / freeze authority | revocada / revocada | RugCheck y GoPlus, consulta 26/12/2026 19:03 UTC |
| Holders / top-10 | 2.991 / 29,63% | RugCheck `totalHolders` y suma de `topHolders[:10].pct`, consulta 26/12/2026 19:03 UTC |
| Holders efectivos del top-10 | 6,1 | (Σp)² / Σp² sobre el top-10 de RugCheck: 10 = los diez con el mismo peso; 1 = uno concentra todo |
| Liquidez bloqueada | pump_fun_amm 100% | RugCheck `markets[].lp.lpLockedPct`, consulta 26/12/2026 19:03 UTC |
| Etiquetas de RugCheck | ninguna | RugCheck `risks[].name` (texto de la fuente), consulta 26/12/2026 19:03 UTC |
| Links | DexScreener: https://dexscreener.com/solana/Ez1erCioiqdBX7bKF6QhbDv3NL24gtCjKeABCt3smu9m · Solscan: https://solscan.io/token/75di7CCrMEZCuWRutH5CXHW2pNAmhLCRfWhMZFSBpump · pump.fun: https://pump.fun/coin/75di7CCrMEZCuWRutH5CXHW2pNAmhLCRfWhMZFSBpump · web: https://pyon-sol.pages.dev/ · twitter: https://x.com/fanaccountpyon?s=11 | consulta 26/12/2026 19:03 UTC |

---

## 🧬 3. Naturaleza del activo

- **Tipo:** Memecoin (grupo a: memecoins micro-cap, doc 23) · origen: lanzada en pump.fun, migrada a pumpswap
- **Categoría / narrativa:** n/d (CoinGecko sin ficha para este contrato; sin narrativa en el registro curado)
- **Qué promete / qué representa:** sin descripción publicada (RugCheck `fileMeta.description` (metadata del token), consulta 26/12/2026 19:03 UTC)
- **Historia:**
  - Par creado el 26/12/2026 01:16 UTC (DexScreener `pairCreatedAt`).
  - Detectado el 26/12/2026 14:25 UTC, con el par a 13,1 h de creado: precio $0,0001320, mcap $131.761, liquidez $25.238.
  - Velas de 1 h de GeckoTerminal (19, desde 26/12/2026 01:00 UTC): apertura $0,00002571 · máximo $0,0001804 (26/12/2026 17:00 UTC) · mínimo $0,00001273 (26/12/2026 01:00 UTC) · último cierre $0,0001384.
  - En la consulta 26/12/2026 19:03 UTC: precio $0,0001524, liquidez $27.684, FDV $152.144.

---

## 🔬 4. Método científico aplicado

**Score:** suma de componentes de `script_82.score_token`, recortada a 0–100. Registrado con el scorer **7.2.1+early-0.2**; vigente: **7.2.1**. Tabla de componentes: Anexo C del doc 24.

**Datos de entrada** (DexScreener vía script_82, al detectar: 26/12/2026 14:25 UTC):

| Dato | Valor |
|---|---|
| Precio | $0,0001320 |
| Liquidez | $25.238 |
| MCap | $131.761 |
| Volumen 24 h | $867.186 |
| Cambio 24 h | +412% |
| Cambio m5 / h1 | +36,7% / +57,6% |
| Volumen m5 / h1 | $8.839 / $21.362 |
| Trades m5 (compras / ventas) | 53 / 56 |
| Edad del par | 13,1 h |
| Score del feed (WS) | 77 |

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

Desglose no reproducible desde los motivos registrados (suma 100 vs score 100; motivos sin regla: Anticipación (lib_early_signals early-0.2): +3 — volume_acceleration: vol 5 min ×5.0 la tasa horaria → +3): no se publica.

**Recalculado con el scorer vigente 7.2.1** sobre los mismos datos (reloj fijado en 2026-12-26T14:25:03+00:00, sin estado previo): **100** · motivos: WS score alto, MCap > $100K, Volumen alto, Volumen en aceleración (5m/1h > 25%), Momentum corto+medio positivo, Volumen activo m5 (>$1K), Liquidez mínima, Pump 24h.

**Población** (scorer 7.2.1, 02_Analisis/shadow_v4/_accumulated.json): 145 de 49.084 tokens analizados (0,30%) quedan ≥ 56. Con score 100, este activo queda en el percentil 99,9 de esa población.
**Baseline de la primaria:** 10,5% (tasa de la población sin filtro, doc 22 §1.1).

---

## ⏱️ 6. Vigencia estimada

- **Ventana operativa:** < 48 h desde 26/12/2026 14:25 UTC, hasta 28/12/2026 14:25 UTC · vigente: quedan 43,4 h.
- **Aceleración al detectar:** cambio m5 +36,7% · h1 +57,6% · h24 +412% · volumen m5/h1 0,41 · edad del par 13,1 h.
- **Precio de entrada** (alerta): $0,0001320.
- **Consulta 26/12/2026 19:03 UTC:** $0,0001524 (+15,5% vs la entrada).
- **Métrica dual de este activo:** n/d (sin consulta de velas).
- **Duración histórica de eventos similares** (aciertos primarios del legado v7.1, n = 38 de 75 con velas, medianas): máximo +113% · mínimo posterior -99,6% · último precio a 48 h -99,5%.

---

## 📚 7. Fuentes verificables

- **Registro de la detección:** `02_Analisis/alerts/alert_75di7CCrMEZCuWRutH5CXHW2pNAmhLCRfWhMZFSBpump_2026-12-26_142503.json` · blob `dd2286bb1a8fbe55cbc4f50cfba461141d2a1dfb` · commit `cb7a547` (2026-12-26T18:49:50Z)
- **Archivo de la corrida:** `01_Datos_Crudos/final_detection/detection_2026-12-26_141925.json` · blob `b031ca451f5f17f6fb9c8b3e3155065bb97ebb9d` · commit `cb7a547` (2026-12-26T18:49:50Z)
- **Alerta:** `02_Analisis/alerts/_all_alerts.json`, timestamp `2026-12-26_142503`, status `active_tracking`.
- **Consultas:**
  - DexScreener (vía script_82): https://api.dexscreener.com/latest/dex/tokens/75di7CCrMEZCuWRutH5CXHW2pNAmhLCRfWhMZFSBpump · registro · 26/12/2026 14:25 UTC
  - DexScreener: https://api.dexscreener.com/latest/dex/tokens/75di7CCrMEZCuWRutH5CXHW2pNAmhLCRfWhMZFSBpump · HTTP 200 · 26/12/2026 19:03 UTC
  - RugCheck: https://api.rugcheck.xyz/v1/tokens/75di7CCrMEZCuWRutH5CXHW2pNAmhLCRfWhMZFSBpump/report · HTTP 200 · 26/12/2026 19:03 UTC
  - GoPlus: https://api.gopluslabs.io/api/v1/solana/token_security?contract_addresses=75di7CCrMEZCuWRutH5CXHW2pNAmhLCRfWhMZFSBpump · HTTP 200 · 26/12/2026 19:03 UTC
  - GeckoTerminal (velas 1 h): https://api.geckoterminal.com/api/v2/networks/solana/pools/Ez1erCioiqdBX7bKF6QhbDv3NL24gtCjKeABCt3smu9m/ohlcv/hour?limit=1000 · HTTP 200 · 26/12/2026 19:03 UTC
  - CoinGecko (ficha por contrato): https://api.coingecko.com/api/v3/coins/solana/contract/75di7CCrMEZCuWRutH5CXHW2pNAmhLCRfWhMZFSBpump · HTTP 404 · 26/12/2026 19:03 UTC
  - Binance (data-api): https://data-api.binance.vision/api/v3/exchangeInfo?symbol=PYONUSDT · HTTP 400 · 26/12/2026 19:03 UTC
  - Coinbase (API pública): https://api.exchange.coinbase.com/products/PYON-USD · HTTP 404 · 26/12/2026 19:03 UTC
- **Consistencia entre fuentes** (diferencia relativa):
  - Liquidez DexScreener vs RugCheck: $27.684 vs $27.751 → 0,24%
  - Precio DexScreener vs último cierre 1 h de GeckoTerminal: $0,0001524 vs $0,0001384 → 9,19%
- **Auditar el score** (desde la raíz del repo; reloj fijado en el momento de la detección):

  ```bash
  python -c "import json,importlib.util as u;from unittest import mock;s=u.spec_from_file_location('s82','04_Config/scripts/script_82_final_detection.py');m=u.module_from_spec(s);s.loader.exec_module(m);d=json.load(open('02_Analisis/alerts/alert_75di7CCrMEZCuWRutH5CXHW2pNAmhLCRfWhMZFSBpump_2026-12-26_142503.json',encoding='utf-8'));d=d.get('75di7CCrMEZCuWRutH5CXHW2pNAmhLCRfWhMZFSBpump',d);p=mock.patch('time.time',return_value=1798295103);p.start();print(m.SCORING_VERSION,m.score_token(d['token'],d.get('dexscreener')))"
  ```

- **Regenerar este dossier:** `python 04_Config/scripts/script_113_dossier_builder.py --mint 75di7CCrMEZCuWRutH5CXHW2pNAmhLCRfWhMZFSBpump --chain solana --stdout`
- **Métrica dual de todas las alertas en sombra:** `python 04_Config/scripts/monitor_shadow.py`
- **Dossier:** versión 1.0 · armado 26/12/2026 19:04 UTC · modo live · huella de los datos de entrada (SHA-256 de `inputs` del .json): `0e66e105a584acba…`
