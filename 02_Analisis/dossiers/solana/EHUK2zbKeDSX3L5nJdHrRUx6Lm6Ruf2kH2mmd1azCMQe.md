# self-replicating Fart (FART) — dossier

🎴 Memecoin en Solana (lanzada en pump.fun, migrada a pumpswap) · precio $0,00002385 · liquidez $9.900 · mcap $23.855 (al detectar)  
Detectado el 01/01/2027 23:51 UTC por: WS score alto, MCap bajo, Volumen alto (score 71, scorer 7.2.1+early-0.2)  
Cómo adquirirlo: Phantom → Jupiter · slippage 10%  
Ventana de la señal: hasta el 03/01/2027 23:51 UTC (< 48 h) · vigente: quedan 45,7 h  
Material educativo y documentación del método. No es asesoría financiera.  

---

## 🛒 1. Cómo adquirir FART

Estudio de cómo se adquiere FART, con los datos de su par.

**Ruta en Solana:** Phantom (https://phantom.app) o Solflare (https://solflare.com) → fondear con SOL o USDC → Jupiter (https://jup.ag) · alternativas: Raydium (https://raydium.io), Orca (https://www.orca.so)

La liquidez principal está en **pumpswap**; un agregador como Jupiter enruta la orden hacia ese pool.

Ruta por exchange centralizado: no cotiza en Binance ni en Coinbase (consulta 02/01/2027 02:06 UTC; CoinGecko sin ficha para este contrato).

### 1.1 Estudio de liquidez del par

| Momento | Pool principal | Liquidez (L) | Slippage sugerido | Impacto $100 | Impacto $1.000 | Impacto $10.000 | Orden con prima 1% | Orden con prima 3% |
|---|---|---|---|---|---|---|---|---|
| al detectar · 01/01/2027 23:51 UTC | pumpswap `7qLbSHW…q1Mj` | $9.900 | 10% | 2,020% | 20,201% | 202,011% | $50 | $149 |
| consulta 02/01/2027 02:05 UTC | pumpswap `7qLbSHW…q1Mj` | $8.801 | 10% | 2,272% | 22,724% | 227,241% | $44 | $132 |

Modelo: pool de producto constante sin comisiones, con la mitad de L del lado cotizado. La prima del precio promedio de ejecución sobre el spot es **2Δ/L**; el tamaño con prima x es **Δ = x·L/2**. Un agregador puede repartir la orden entre pools. Sin L conocida (bonding curve), el monto exacto lo muestra el DEX. Slippage por tramo de L [H, doc 24 §1.2].

### 1.2 Pasos

1. Instalar la wallet: Phantom (https://phantom.app) o Solflare (https://solflare.com)
2. Fondearla con SOL o USDC, comprados en Binance, Coinbase o Kraken y enviados a la dirección de la wallet. Dejar un resto de SOL para las comisiones de red
3. Conectar la wallet a Jupiter (https://jup.ag); la liquidez principal está en pumpswap
4. Pegar el mint y verificar que coincide carácter por carácter: `EHUK2zbKeDSX3L5nJdHrRUx6Lm6Ruf2kH2mmd1azCMQe`
5. Configurar el slippage: 10% (liquidez $8.801, consulta 02/01/2027 02:05 UTC)
6. Verificar el contrato en Solscan (https://solscan.io/token/EHUK2zbKeDSX3L5nJdHrRUx6Lm6Ruf2kH2mmd1azCMQe) y el par en DexScreener (https://dexscreener.com/solana/7qLbSHWB7qfRVPxJBYffyg4EQ6QDhVqiY2XPQHpHq1Mj); mint authority / freeze authority: revocada / revocada · holders 77.460 · top-10 44,82% (consulta 02/01/2027 02:05 UTC)
7. Ejecutar el swap
8. Confirmar la transacción en Solscan. Si el token no aparece en la wallet, agregarlo pegando el mint

### 1.3 Verificación previa

- Contrato en Solscan: https://solscan.io/token/EHUK2zbKeDSX3L5nJdHrRUx6Lm6Ruf2kH2mmd1azCMQe
- Par en DexScreener: https://dexscreener.com/solana/7qLbSHWB7qfRVPxJBYffyg4EQ6QDhVqiY2XPQHpHq1Mj
- Página del lanzamiento (pump.fun): https://pump.fun/coin/EHUK2zbKeDSX3L5nJdHrRUx6Lm6Ruf2kH2mmd1azCMQe
- Datos para comparar: mint authority / freeze authority: revocada / revocada · holders 77.460 · top-10 44,82% (consulta 02/01/2027 02:05 UTC)
- [P] enlaces de swap con el par precargado: pendientes de verificación manual de Dirección (doc 24 §1.5); hasta entonces, sitio oficial + mint para pegar

---

## 📊 2. Identificación del activo

| Campo | Valor | Fuente / momento |
|---|---|---|
| Nombre / symbol | self-replicating Fart / FART | registro de la detección (trending) |
| Mint / contrato | `EHUK2zbKeDSX3L5nJdHrRUx6Lm6Ruf2kH2mmd1azCMQe` | registro de la detección |
| Chain / DEX / par | Solana / pumpswap / `7qLbSHWB7qfRVPxJBYffyg4EQ6QDhVqiY2XPQHpHq1Mj` | DexScreener, al detectar (30 par(es) en la consulta 02/01/2027 02:05 UTC) |
| Deployer | `9fhRTxjTBG259s5RtKGzM6XGJHCCn1cN4o541DcouxjX` | RugCheck `creator` |
| Par creado | 01/01/2027 09:49 UTC | DexScreener `pairCreatedAt` |
| Edad del par al detectar / al alertar / ahora | 14,0 h / 14,0 h / 16,3 h | cálculo con `pairCreatedAt` |
| Mint / freeze authority | revocada / revocada | RugCheck y GoPlus, consulta 02/01/2027 02:05 UTC |
| Holders / top-10 | 77.460 / 44,82% | RugCheck `totalHolders` y suma de `topHolders[:10].pct`, consulta 02/01/2027 02:05 UTC |
| Holders efectivos del top-10 | 2,9 | (Σp)² / Σp² sobre el top-10 de RugCheck: 10 = los diez con el mismo peso; 1 = uno concentra todo |
| Liquidez bloqueada | pump_fun_amm 100%; meteoraDlmm 0% | RugCheck `markets[].lp.lpLockedPct`, consulta 02/01/2027 02:05 UTC |
| Etiquetas de RugCheck | ninguna | RugCheck `risks[].name` (texto de la fuente), consulta 02/01/2027 02:05 UTC |
| Links | DexScreener: https://dexscreener.com/solana/7qLbSHWB7qfRVPxJBYffyg4EQ6QDhVqiY2XPQHpHq1Mj · Solscan: https://solscan.io/token/EHUK2zbKeDSX3L5nJdHrRUx6Lm6Ruf2kH2mmd1azCMQe · pump.fun: https://pump.fun/coin/EHUK2zbKeDSX3L5nJdHrRUx6Lm6Ruf2kH2mmd1azCMQe · web: https://self-replicating-fart.pages.dev/ · twitter: https://x.com/Fart0nyou | consulta 02/01/2027 02:05 UTC |

---

## 🧬 3. Naturaleza del activo

- **Tipo:** Memecoin (grupo a: memecoins micro-cap, doc 23) · origen: lanzada en pump.fun, migrada a pumpswap
- **Categoría / narrativa:** scanner multi-chain: grupo a (memecoins micro-cap, trending_pools de solana)
- **Qué promete / qué representa:** sin descripción publicada (RugCheck `fileMeta.description` (metadata del token), consulta 02/01/2027 02:05 UTC)
- **Historia:**
  - Par creado el 01/01/2027 09:49 UTC (DexScreener `pairCreatedAt`).
  - Detectado el 01/01/2027 23:51 UTC, con el par a 14,0 h de creado: precio $0,00002385, mcap $23.855, liquidez $9.900.
  - Velas de 1 h de GeckoTerminal (18, desde 01/01/2027 09:00 UTC): apertura $0,00002451 · máximo $0,0002397 (01/01/2027 18:00 UTC) · mínimo $0,00001658 (02/01/2027 01:00 UTC) · último cierre $0,00002025.
  - En la consulta 02/01/2027 02:05 UTC: precio $0,00001932, liquidez $8.801, FDV $19.324.

---

## 🔬 4. Método científico aplicado

**Score:** suma de componentes de `script_82.score_token`, recortada a 0–100. Registrado con el scorer **7.2.1+early-0.2**; vigente: **7.2.1**. Tabla de componentes: Anexo C del doc 24.

**Datos de entrada** (DexScreener vía script_82, al detectar: 01/01/2027 23:51 UTC):

| Dato | Valor |
|---|---|
| Precio | $0,00002385 |
| Liquidez | $9.900 |
| MCap | $23.855 |
| Volumen 24 h | $841.853 |
| Cambio 24 h | -5% |
| Cambio m5 / h1 | -11,4% / -49,0% |
| Volumen m5 / h1 | $2.110 / $11.176 |
| Trades m5 (compras / ventas) | 99 / 52 |
| Edad del par | 14,0 h |
| Score del feed (WS) | 65 |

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

Desglose no reproducible desde los motivos registrados (suma 69 vs score 71; motivos sin regla: Anticipación (lib_early_signals early-0.2): +2 — volume_acceleration: vol 5 min ×2.3 la tasa horaria → +0.92; buy_pressure_shift: compras 66% en 5 min vs 48% en 1 h → +1.56): no se publica.

**Recalculado con el scorer vigente 7.2.1** sobre los mismos datos (reloj fijado en 2027-01-01T23:51:04+00:00, sin estado previo): **69** · motivos: WS score alto, MCap bajo, Volumen alto, Buy pressure >60%, Volumen activo m5 (>$1K), Liquidez baja.

**Población** (scorer 7.2.1, 02_Analisis/shadow_v4/_accumulated.json): 150 de 49.697 tokens analizados (0,30%) quedan ≥ 56. Con score 69, este activo queda en el percentil 99,8 de esa población.
**Baseline de la primaria:** 10,5% (tasa de la población sin filtro, doc 22 §1.1).

---

## ⏱️ 6. Vigencia estimada

- **Ventana operativa:** < 48 h desde 01/01/2027 23:51 UTC, hasta 03/01/2027 23:51 UTC · vigente: quedan 45,7 h.
- **Aceleración al detectar:** cambio m5 -11,4% · h1 -49,0% · h24 -5% · volumen m5/h1 0,19 · edad del par 14,0 h.
- **Precio de entrada** (alerta): $0,00002385.
- **Consulta 02/01/2027 02:05 UTC:** $0,00001932 (-19,0% vs la entrada).
- **Métrica dual de este activo:** n/d (sin consulta de velas).
- **Duración histórica de eventos similares** (aciertos primarios del legado v7.1, n = 38 de 75 con velas, medianas): máximo +113% · mínimo posterior -99,6% · último precio a 48 h -99,5%.

---

## 📚 7. Fuentes verificables

- **Registro de la detección:** `02_Analisis/alerts/alert_EHUK2zbKeDSX3L5nJdHrRUx6Lm6Ruf2kH2mmd1azCMQe_2027-01-01_235104.json` · blob `406f2385618905878374cfe419ccff6730f143ac` · commit `d9cf329` (2027-01-02T01:54:20Z)
- **Alerta:** `02_Analisis/alerts/_all_alerts.json`, timestamp `2027-01-01_235104`, status `active_tracking`.
- **Consultas:**
  - DexScreener (vía script_82): https://api.dexscreener.com/latest/dex/tokens/EHUK2zbKeDSX3L5nJdHrRUx6Lm6Ruf2kH2mmd1azCMQe · registro · 01/01/2027 23:51 UTC
  - DexScreener: https://api.dexscreener.com/latest/dex/tokens/EHUK2zbKeDSX3L5nJdHrRUx6Lm6Ruf2kH2mmd1azCMQe · HTTP 200 · 02/01/2027 02:05 UTC
  - RugCheck: https://api.rugcheck.xyz/v1/tokens/EHUK2zbKeDSX3L5nJdHrRUx6Lm6Ruf2kH2mmd1azCMQe/report · HTTP 200 · 02/01/2027 02:05 UTC
  - GoPlus: https://api.gopluslabs.io/api/v1/solana/token_security?contract_addresses=EHUK2zbKeDSX3L5nJdHrRUx6Lm6Ruf2kH2mmd1azCMQe · HTTP 200 · 02/01/2027 02:06 UTC
  - GeckoTerminal (velas 1 h): https://api.geckoterminal.com/api/v2/networks/solana/pools/7qLbSHWB7qfRVPxJBYffyg4EQ6QDhVqiY2XPQHpHq1Mj/ohlcv/hour?limit=1000 · HTTP 200 · 02/01/2027 02:06 UTC
  - CoinGecko (ficha por contrato): https://api.coingecko.com/api/v3/coins/solana/contract/EHUK2zbKeDSX3L5nJdHrRUx6Lm6Ruf2kH2mmd1azCMQe · HTTP 404 · 02/01/2027 02:06 UTC
  - Binance (data-api): https://data-api.binance.vision/api/v3/exchangeInfo?symbol=FARTUSDT · HTTP 400 · 02/01/2027 02:06 UTC
  - Coinbase (API pública): https://api.exchange.coinbase.com/products/FART-USD · HTTP 404 · 02/01/2027 02:06 UTC
- **Consistencia entre fuentes** (diferencia relativa):
  - Liquidez DexScreener vs RugCheck: $8.801 vs $9.128 → 3,58%
  - Precio DexScreener vs último cierre 1 h de GeckoTerminal: $0,00001932 vs $0,00002025 → 4,59%
- **Auditar el score** (desde la raíz del repo; reloj fijado en el momento de la detección):

  ```bash
  python -c "import json,importlib.util as u;from unittest import mock;s=u.spec_from_file_location('s82','04_Config/scripts/script_82_final_detection.py');m=u.module_from_spec(s);s.loader.exec_module(m);d=json.load(open('02_Analisis/alerts/alert_EHUK2zbKeDSX3L5nJdHrRUx6Lm6Ruf2kH2mmd1azCMQe_2027-01-01_235104.json',encoding='utf-8'));d=d.get('EHUK2zbKeDSX3L5nJdHrRUx6Lm6Ruf2kH2mmd1azCMQe',d);p=mock.patch('time.time',return_value=1798847464);p.start();print(m.SCORING_VERSION,m.score_token(d['token'],d.get('dexscreener')))"
  ```

- **Regenerar este dossier:** `python 04_Config/scripts/script_113_dossier_builder.py --mint EHUK2zbKeDSX3L5nJdHrRUx6Lm6Ruf2kH2mmd1azCMQe --chain solana --stdout`
- **Métrica dual de todas las alertas en sombra:** `python 04_Config/scripts/monitor_shadow.py`
- **Dossier:** versión 1.0 · armado 02/01/2027 02:06 UTC · modo live · huella de los datos de entrada (SHA-256 de `inputs` del .json): `6191119505cfa5ac…`
