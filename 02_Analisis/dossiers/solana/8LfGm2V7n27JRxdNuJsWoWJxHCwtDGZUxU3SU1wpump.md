# Live Until 2027 (2027) — dossier

🎴 Memecoin en Solana (lanzada en pump.fun, migrada a pumpswap) · precio $0,0004347 · liquidez $47.347 · mcap $434.729 (al detectar)  
Detectado el 28/12/2026 11:45 UTC por: WS score alto, MCap > $100K, Volumen masivo (score 83, scorer 7.2.1)  
Cómo adquirirlo: Phantom → Jupiter · slippage 10%  
Ventana de la señal: hasta el 30/12/2026 11:45 UTC (< 48 h) · vigente: quedan 48,0 h  
Material educativo y documentación del método. No es asesoría financiera.  

---

## 🛒 1. Cómo adquirir 2027

Estudio de cómo se adquiere 2027, con los datos de su par.

**Ruta en Solana:** Phantom (https://phantom.app) o Solflare (https://solflare.com) → fondear con SOL o USDC → Jupiter (https://jup.ag) · alternativas: Raydium (https://raydium.io), Orca (https://www.orca.so)

La liquidez principal está en **pumpswap**; un agregador como Jupiter enruta la orden hacia ese pool.

Ruta por exchange centralizado: no cotiza en Binance ni en Coinbase (consulta 28/12/2026 11:46 UTC; CoinGecko sin ficha para este contrato).

### 1.1 Estudio de liquidez del par

| Momento | Pool principal | Liquidez (L) | Slippage sugerido | Impacto $100 | Impacto $1.000 | Impacto $10.000 | Orden con prima 1% | Orden con prima 3% |
|---|---|---|---|---|---|---|---|---|
| al detectar · 28/12/2026 11:45 UTC | pumpswap `Rd3cUub…5CDN` | $47.347 | 10% | 0,422% | 4,224% | 42,241% | $237 | $710 |
| consulta 28/12/2026 11:46 UTC | pumpswap `Rd3cUub…5CDN` | $47.206 | 10% | 0,424% | 4,237% | 42,367% | $236 | $708 |

Modelo: pool de producto constante sin comisiones, con la mitad de L del lado cotizado. La prima del precio promedio de ejecución sobre el spot es **2Δ/L**; el tamaño con prima x es **Δ = x·L/2**. Un agregador puede repartir la orden entre pools. Sin L conocida (bonding curve), el monto exacto lo muestra el DEX. Slippage por tramo de L [H, doc 24 §1.2].

### 1.2 Pasos

1. Instalar la wallet: Phantom (https://phantom.app) o Solflare (https://solflare.com)
2. Fondearla con SOL o USDC, comprados en Binance, Coinbase o Kraken y enviados a la dirección de la wallet. Dejar un resto de SOL para las comisiones de red
3. Conectar la wallet a Jupiter (https://jup.ag); la liquidez principal está en pumpswap
4. Pegar el mint y verificar que coincide carácter por carácter: `8LfGm2V7n27JRxdNuJsWoWJxHCwtDGZUxU3SU1wpump`
5. Configurar el slippage: 10% (liquidez $47.206, consulta 28/12/2026 11:46 UTC)
6. Verificar el contrato en Solscan (https://solscan.io/token/8LfGm2V7n27JRxdNuJsWoWJxHCwtDGZUxU3SU1wpump) y el par en DexScreener (https://dexscreener.com/solana/Rd3cUubAvp1V43QhGGsqunFbpSDnBU8a7iykyVM5CDN); mint authority / freeze authority: revocada / revocada · holders 9.417 · top-10 18,55% (consulta 28/12/2026 11:46 UTC)
7. Ejecutar el swap
8. Confirmar la transacción en Solscan. Si el token no aparece en la wallet, agregarlo pegando el mint

### 1.3 Verificación previa

- Contrato en Solscan: https://solscan.io/token/8LfGm2V7n27JRxdNuJsWoWJxHCwtDGZUxU3SU1wpump
- Par en DexScreener: https://dexscreener.com/solana/Rd3cUubAvp1V43QhGGsqunFbpSDnBU8a7iykyVM5CDN
- Página del lanzamiento (pump.fun): https://pump.fun/coin/8LfGm2V7n27JRxdNuJsWoWJxHCwtDGZUxU3SU1wpump
- Datos para comparar: mint authority / freeze authority: revocada / revocada · holders 9.417 · top-10 18,55% (consulta 28/12/2026 11:46 UTC)
- [P] enlaces de swap con el par precargado: pendientes de verificación manual de Dirección (doc 24 §1.5); hasta entonces, sitio oficial + mint para pegar

---

## 📊 2. Identificación del activo

| Campo | Valor | Fuente / momento |
|---|---|---|
| Nombre / symbol | Live Until 2027 / 2027 | registro de la detección (trending) |
| Mint / contrato | `8LfGm2V7n27JRxdNuJsWoWJxHCwtDGZUxU3SU1wpump` | registro de la detección |
| Chain / DEX / par | Solana / pumpswap / `Rd3cUubAvp1V43QhGGsqunFbpSDnBU8a7iykyVM5CDN` | DexScreener, al detectar (30 par(es) en la consulta 28/12/2026 11:46 UTC) |
| Deployer | `uatQWmjrJaix7x1fbuPXyYGeFKCrypG96HvXJb5xApY` | RugCheck `creator` |
| Par creado | 28/12/2026 03:43 UTC | DexScreener `pairCreatedAt` |
| Edad del par al detectar / al alertar / ahora | 8,0 h / 8,0 h / 8,0 h | cálculo con `pairCreatedAt` |
| Mint / freeze authority | revocada / revocada | RugCheck y GoPlus, consulta 28/12/2026 11:46 UTC |
| Holders / top-10 | 9.417 / 18,55% | RugCheck `totalHolders` y suma de `topHolders[:10].pct`, consulta 28/12/2026 11:46 UTC |
| Holders efectivos del top-10 | 6,5 | (Σp)² / Σp² sobre el top-10 de RugCheck: 10 = los diez con el mismo peso; 1 = uno concentra todo |
| Liquidez bloqueada | pump_fun_amm 100%; meteoraDlmm 0%; meteoraDlmm 0%; meteoraDlmm 0%; meteora_damm_v2 0%; orca 0%; meteora_damm_v2 0%; meteoraDlmm 0% | RugCheck `markets[].lp.lpLockedPct`, consulta 28/12/2026 11:46 UTC |
| Etiquetas de RugCheck | ninguna | RugCheck `risks[].name` (texto de la fuente), consulta 28/12/2026 11:46 UTC |
| Links | DexScreener: https://dexscreener.com/solana/Rd3cUubAvp1V43QhGGsqunFbpSDnBU8a7iykyVM5CDN · Solscan: https://solscan.io/token/8LfGm2V7n27JRxdNuJsWoWJxHCwtDGZUxU3SU1wpump · pump.fun: https://pump.fun/coin/8LfGm2V7n27JRxdNuJsWoWJxHCwtDGZUxU3SU1wpump · web: https://2027fun.lol/ · twitter: https://x.com/i/spaces/1VNdJyeqLnPoWL | consulta 28/12/2026 11:46 UTC |

---

## 🧬 3. Naturaleza del activo

- **Tipo:** Memecoin (grupo a: memecoins micro-cap, doc 23) · origen: lanzada en pump.fun, migrada a pumpswap
- **Categoría / narrativa:** scanner multi-chain: grupo a (memecoins micro-cap, trending_pools de solana)
- **Qué promete / qué representa:** sin descripción publicada (RugCheck `fileMeta.description` (metadata del token), consulta 28/12/2026 11:46 UTC)
- **Historia:**
  - Par creado el 28/12/2026 03:43 UTC (DexScreener `pairCreatedAt`).
  - Detectado el 28/12/2026 11:45 UTC, con el par a 8,0 h de creado: precio $0,0004347, mcap $434.729, liquidez $47.347.
  - Velas de 1 h de GeckoTerminal (9, desde 28/12/2026 03:00 UTC): apertura $0,00002531 · máximo $0,0009745 (28/12/2026 07:00 UTC) · mínimo $0,00001525 (28/12/2026 04:00 UTC) · último cierre $0,0004292.
  - En la consulta 28/12/2026 11:46 UTC: precio $0,0004321, liquidez $47.206, FDV $432.124.

---

## 🔬 4. Método científico aplicado

**Score:** suma de componentes de `script_82.score_token`, recortada a 0–100. Registrado con el scorer **7.2.1**; vigente: **7.2.1**. Tabla de componentes: Anexo C del doc 24.

**Datos de entrada** (DexScreener vía script_82, al detectar: 28/12/2026 11:45 UTC):

| Dato | Valor |
|---|---|
| Precio | $0,0004347 |
| Liquidez | $47.347 |
| MCap | $434.729 |
| Volumen 24 h | $2.214.399 |
| Cambio 24 h | +1.593% |
| Cambio m5 / h1 | -5,7% / +7,8% |
| Volumen m5 / h1 | $1.915 / $123.056 |
| Trades m5 (compras / ventas) | 40 / 45 |
| Edad del par | 8,0 h |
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

Desglose reconstruido desde los motivos registrados; suma 83 = score registrado 83 [V].

| Componente | Condición | Valor observado | Puntos |
|---|---|---|---|
| Score del feed | score WS × 0,3 | WS 77 × 0,3 | +23,1 |
| MCap | ≥ $100K | $434.729 | +15 |
| Volumen 24 h | ≥ $1M | $2.214.399 | +20 |
| Volumen m5 | > $1K (par maduro) | $1.915 | +10 |
| Liquidez | ≥ $20K | $47.347 | +5 |
| Cambio 24 h | ≥ +50% | +1.593% | +10 |
| Sobrecompra | cambio 24 h > 500% con liq/mcap ≥ 3% | +1.593% · liq/mcap 10,9% | +0 |
| **Total** | recortado a 0–100 |  | **83** |

**Recalculado con el scorer vigente 7.2.1** sobre los mismos datos (reloj fijado en 2026-12-28T11:45:36+00:00, sin estado previo): **83** · motivos: WS score alto, MCap > $100K, Volumen masivo, Volumen activo m5 (>$1K), Liquidez mínima, Pump 24h, SOBRECOMPRA MEDIA (>500%) + liq/mcap=10.9% >=3% (sin penalización).

**Población** (scorer 7.2.1, 02_Analisis/shadow_v4/_accumulated.json): 149 de 49.250 tokens analizados (0,30%) quedan ≥ 56. Con score 83, este activo queda en el percentil 99,8 de esa población.
**Baseline de la primaria:** 10,5% (tasa de la población sin filtro, doc 22 §1.1).

---

## ⏱️ 6. Vigencia estimada

- **Ventana operativa:** < 48 h desde 28/12/2026 11:45 UTC, hasta 30/12/2026 11:45 UTC · vigente: quedan 48,0 h.
- **Aceleración al detectar:** cambio m5 -5,7% · h1 +7,8% · h24 +1.593% · volumen m5/h1 0,02 · edad del par 8,0 h.
- **Precio de entrada** (alerta): $0,0004347.
- **Consulta 28/12/2026 11:46 UTC:** $0,0004321 (-0,6% vs la entrada).
- **Métrica dual de este activo:** n/d (sin consulta de velas).
- **Duración histórica de eventos similares** (aciertos primarios del legado v7.1, n = 38 de 75 con velas, medianas): máximo +113% · mínimo posterior -99,6% · último precio a 48 h -99,5%.

---

## 📚 7. Fuentes verificables

- **Registro de la detección:** `02_Analisis/alerts/alert_8LfGm2V7n27JRxdNuJsWoWJxHCwtDGZUxU3SU1wpump_2026-12-28_114549.json` · blob `0ad946be2ffaf091b7ccdd1bcebb242ac5bc417c` · commit pendiente (archivo sin commitear)
- **Archivo de la corrida:** `01_Datos_Crudos/final_detection/detection_2026-12-28_114033.json` · blob `5ebbd97c6de1deff58192dc639233c96a772718c` · commit pendiente (archivo sin commitear)
- **Alerta:** `02_Analisis/alerts/_all_alerts.json`, timestamp `2026-12-28_114549`, status `active_tracking`.
- **Consultas:**
  - DexScreener (vía script_82): https://api.dexscreener.com/latest/dex/tokens/8LfGm2V7n27JRxdNuJsWoWJxHCwtDGZUxU3SU1wpump · registro · 28/12/2026 11:45 UTC
  - DexScreener: https://api.dexscreener.com/latest/dex/tokens/8LfGm2V7n27JRxdNuJsWoWJxHCwtDGZUxU3SU1wpump · HTTP 200 · 28/12/2026 11:46 UTC
  - RugCheck: https://api.rugcheck.xyz/v1/tokens/8LfGm2V7n27JRxdNuJsWoWJxHCwtDGZUxU3SU1wpump/report · HTTP 200 · 28/12/2026 11:46 UTC
  - GoPlus: https://api.gopluslabs.io/api/v1/solana/token_security?contract_addresses=8LfGm2V7n27JRxdNuJsWoWJxHCwtDGZUxU3SU1wpump · HTTP 200 · 28/12/2026 11:46 UTC
  - GeckoTerminal (velas 1 h): https://api.geckoterminal.com/api/v2/networks/solana/pools/Rd3cUubAvp1V43QhGGsqunFbpSDnBU8a7iykyVM5CDN/ohlcv/hour?limit=1000 · HTTP 200 · 28/12/2026 11:46 UTC
  - CoinGecko (ficha por contrato): https://api.coingecko.com/api/v3/coins/solana/contract/8LfGm2V7n27JRxdNuJsWoWJxHCwtDGZUxU3SU1wpump · HTTP 404 · 28/12/2026 11:46 UTC
  - Binance (data-api): https://data-api.binance.vision/api/v3/exchangeInfo?symbol=2027USDT · HTTP 400 · 28/12/2026 11:46 UTC
  - Coinbase (API pública): https://api.exchange.coinbase.com/products/2027-USD · HTTP 404 · 28/12/2026 11:46 UTC
- **Consistencia entre fuentes** (diferencia relativa):
  - Liquidez DexScreener vs RugCheck: $47.206 vs $85.099 → 44,53%
  - Precio DexScreener vs último cierre 1 h de GeckoTerminal: $0,0004321 vs $0,0004292 → 0,68%
- **Auditar el score** (desde la raíz del repo; reloj fijado en el momento de la detección):

  ```bash
  python -c "import json,importlib.util as u;from unittest import mock;s=u.spec_from_file_location('s82','04_Config/scripts/script_82_final_detection.py');m=u.module_from_spec(s);s.loader.exec_module(m);d=json.load(open('02_Analisis/alerts/alert_8LfGm2V7n27JRxdNuJsWoWJxHCwtDGZUxU3SU1wpump_2026-12-28_114549.json',encoding='utf-8'));d=d.get('8LfGm2V7n27JRxdNuJsWoWJxHCwtDGZUxU3SU1wpump',d);p=mock.patch('time.time',return_value=1798458336);p.start();print(m.SCORING_VERSION,m.score_token(d['token'],d.get('dexscreener')))"
  ```

- **Regenerar este dossier:** `python 04_Config/scripts/script_113_dossier_builder.py --mint 8LfGm2V7n27JRxdNuJsWoWJxHCwtDGZUxU3SU1wpump --chain solana --stdout`
- **Métrica dual de todas las alertas en sombra:** `python 04_Config/scripts/monitor_shadow.py`
- **Dossier:** versión 1.0 · armado 28/12/2026 11:46 UTC · modo live · huella de los datos de entrada (SHA-256 de `inputs` del .json): `9a08d732d61a506c…`
