# Between Breaths (GRINCH) — dossier

🎴 Memecoin en Solana (lanzada en pump.fun, migrada a pumpswap) · precio $0,0001617 · liquidez $30.218 · mcap $161.405 (al detectar)  
Detectado el 24/12/2026 01:35 UTC por: WS score alto, MCap > $100K, Volumen alto (score 62, scorer 7.2.1+early-0.2)  
Cómo adquirirlo: Phantom → Jupiter · slippage 10%  
Ventana de la señal: hasta el 26/12/2026 01:35 UTC (< 48 h) · vigente: quedan 47,3 h  
Material educativo y documentación del método. No es asesoría financiera.  

---

## 🛒 1. Cómo adquirir GRINCH

Estudio de cómo se adquiere GRINCH, con los datos de su par.

**Ruta en Solana:** Phantom (https://phantom.app) o Solflare (https://solflare.com) → fondear con SOL o USDC → Jupiter (https://jup.ag) · alternativas: Raydium (https://raydium.io), Orca (https://www.orca.so)

La liquidez principal está en **pumpswap**; un agregador como Jupiter enruta la orden hacia ese pool.

Ruta por exchange centralizado: no cotiza en Binance ni en Coinbase (consulta 24/12/2026 02:14 UTC; CoinGecko sin pares de este contrato en esos exchanges).

### 1.1 Estudio de liquidez del par

| Momento | Pool principal | Liquidez (L) | Slippage sugerido | Impacto $100 | Impacto $1.000 | Impacto $10.000 | Orden con prima 1% | Orden con prima 3% |
|---|---|---|---|---|---|---|---|---|
| al detectar · 24/12/2026 01:35 UTC | pumpswap `AR7uKw3…ESPd` | $30.218 | 10% | 0,662% | 6,618% | 66,185% | $151 | $453 |
| consulta 24/12/2026 02:14 UTC | pumpswap `AR7uKw3…ESPd` | $30.225 | 10% | 0,662% | 6,617% | 66,170% | $151 | $453 |

Modelo: pool de producto constante sin comisiones, con la mitad de L del lado cotizado. La prima del precio promedio de ejecución sobre el spot es **2Δ/L**; el tamaño con prima x es **Δ = x·L/2**. Un agregador puede repartir la orden entre pools. Sin L conocida (bonding curve), el monto exacto lo muestra el DEX. Slippage por tramo de L [H, doc 24 §1.2].

### 1.2 Pasos

1. Instalar la wallet: Phantom (https://phantom.app) o Solflare (https://solflare.com)
2. Fondearla con SOL o USDC, comprados en Binance, Coinbase o Kraken y enviados a la dirección de la wallet. Dejar un resto de SOL para las comisiones de red
3. Conectar la wallet a Jupiter (https://jup.ag); la liquidez principal está en pumpswap
4. Pegar el mint y verificar que coincide carácter por carácter: `6n6cTtJYF2o3PfhQhZ1gwLJvvq3NgLVWkZNphupypump`
5. Configurar el slippage: 10% (liquidez $30.225, consulta 24/12/2026 02:14 UTC)
6. Verificar el contrato en Solscan (https://solscan.io/token/6n6cTtJYF2o3PfhQhZ1gwLJvvq3NgLVWkZNphupypump) y el par en DexScreener (https://dexscreener.com/solana/AR7uKw36mnkoQKTn4rgHPUqWnwzPZsymo2DRb6WaESPd); mint authority / freeze authority: revocada / revocada · holders 3.857 · top-10 33,10% (consulta 24/12/2026 02:14 UTC)
7. Ejecutar el swap
8. Confirmar la transacción en Solscan. Si el token no aparece en la wallet, agregarlo pegando el mint

### 1.3 Verificación previa

- Contrato en Solscan: https://solscan.io/token/6n6cTtJYF2o3PfhQhZ1gwLJvvq3NgLVWkZNphupypump
- Par en DexScreener: https://dexscreener.com/solana/AR7uKw36mnkoQKTn4rgHPUqWnwzPZsymo2DRb6WaESPd
- Página del lanzamiento (pump.fun): https://pump.fun/coin/6n6cTtJYF2o3PfhQhZ1gwLJvvq3NgLVWkZNphupypump
- Datos para comparar: mint authority / freeze authority: revocada / revocada · holders 3.857 · top-10 33,10% (consulta 24/12/2026 02:14 UTC)
- [P] enlaces de swap con el par precargado: pendientes de verificación manual de Dirección (doc 24 §1.5); hasta entonces, sitio oficial + mint para pegar

---

## 📊 2. Identificación del activo

| Campo | Valor | Fuente / momento |
|---|---|---|
| Nombre / symbol | Between Breaths / GRINCH | registro de la detección (trending) |
| Mint / contrato | `6n6cTtJYF2o3PfhQhZ1gwLJvvq3NgLVWkZNphupypump` | registro de la detección |
| Chain / DEX / par | Solana / pumpswap / `AR7uKw36mnkoQKTn4rgHPUqWnwzPZsymo2DRb6WaESPd` | DexScreener, al detectar (7 par(es) en la consulta 24/12/2026 02:14 UTC) |
| Deployer | `7pX4qDxhvpmDuC735QtXV9veip1RryjpjY5PEVWBMZJP` | RugCheck `creator` |
| Par creado | 22/12/2026 12:30 UTC | DexScreener `pairCreatedAt` |
| Edad del par al detectar / al alertar / ahora | 37,1 h / 37,1 h / 37,7 h | cálculo con `pairCreatedAt` |
| Mint / freeze authority | revocada / revocada | RugCheck y GoPlus, consulta 24/12/2026 02:14 UTC |
| Holders / top-10 | 3.857 / 33,10% | RugCheck `totalHolders` y suma de `topHolders[:10].pct`, consulta 24/12/2026 02:14 UTC |
| Holders efectivos del top-10 | 6,8 | (Σp)² / Σp² sobre el top-10 de RugCheck: 10 = los diez con el mismo peso; 1 = uno concentra todo |
| Liquidez bloqueada | pump_fun_amm 100%; meteoraDlmm 0% | RugCheck `markets[].lp.lpLockedPct`, consulta 24/12/2026 02:14 UTC |
| Etiquetas de RugCheck | ninguna | RugCheck `risks[].name` (texto de la fuente), consulta 24/12/2026 02:14 UTC |
| Links | DexScreener: https://dexscreener.com/solana/AR7uKw36mnkoQKTn4rgHPUqWnwzPZsymo2DRb6WaESPd · Solscan: https://solscan.io/token/6n6cTtJYF2o3PfhQhZ1gwLJvvq3NgLVWkZNphupypump · pump.fun: https://pump.fun/coin/6n6cTtJYF2o3PfhQhZ1gwLJvvq3NgLVWkZNphupypump · twitter: https://x.com/grinchpolarbear?s=11 | consulta 24/12/2026 02:14 UTC |

---

## 🧬 3. Naturaleza del activo

- **Tipo:** Memecoin (grupo a: memecoins micro-cap, doc 23) · origen: lanzada en pump.fun, migrada a pumpswap
- **Categoría / narrativa:** CoinGecko: Solana Ecosystem, Meme, Solana Meme, Pump.fun Ecosystem
- **Qué promete / qué representa:** sin descripción publicada (RugCheck `fileMeta.description` (metadata del token), consulta 24/12/2026 02:14 UTC)
- **Historia:**
  - Par creado el 22/12/2026 12:30 UTC (DexScreener `pairCreatedAt`).
  - Detectado el 24/12/2026 01:35 UTC, con el par a 37,1 h de creado: precio $0,0001617, mcap $161.405, liquidez $30.218.
  - Velas de 1 h de GeckoTerminal (39, desde 22/12/2026 12:00 UTC): apertura $0,00002249 · máximo $0,0005215 (23/12/2026 14:00 UTC) · mínimo $0,00001180 (22/12/2026 12:00 UTC) · último cierre $0,0001651.
  - En la consulta 24/12/2026 02:14 UTC: precio $0,0001614, liquidez $30.225, FDV $161.135.

---

## 🔬 4. Método científico aplicado

**Score:** suma de componentes de `script_82.score_token`, recortada a 0–100. Registrado con el scorer **7.2.1+early-0.2**; vigente: **7.2.1**. Tabla de componentes: Anexo C del doc 24.

**Datos de entrada** (DexScreener vía script_82, al detectar: 24/12/2026 01:35 UTC):

| Dato | Valor |
|---|---|
| Precio | $0,0001617 |
| Liquidez | $30.218 |
| MCap | $161.405 |
| Volumen 24 h | $837.730 |
| Cambio 24 h | +43% |
| Cambio m5 / h1 | -20,3% / -29,6% |
| Volumen m5 / h1 | $8.966 / $33.820 |
| Trades m5 (compras / ventas) | 70 / 30 |
| Edad del par | 37,1 h |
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

Desglose no reproducible desde los motivos registrados (suma 60 vs score 62; motivos sin regla: Anticipación (lib_early_signals early-0.2): +2 — volume_acceleration: vol 5 min ×3.2 la tasa horaria → +2.02; buy_pressure_shift: compras 70% en 5 min vs 65% en 1 h → +0.47): no se publica.

**Recalculado con el scorer vigente 7.2.1** sobre los mismos datos (reloj fijado en 2026-12-24T01:35:03+00:00, sin estado previo): **60** · motivos: WS score alto, MCap > $100K, Volumen alto, Volumen en aceleración (5m/1h > 25%), Buy pressure >60%, Volumen activo m5 (>$1K), Par >24h, no nativo pump.fun, Liquidez mínima, Subida 24h.

**Población** (scorer 7.2.1, 02_Analisis/shadow_v4/_accumulated.json): 141 de 48.825 tokens analizados (0,29%) quedan ≥ 56. Con score 60, este activo queda en el percentil 99,7 de esa población.
**Baseline de la primaria:** 10,5% (tasa de la población sin filtro, doc 22 §1.1).

---

## ⏱️ 6. Vigencia estimada

- **Ventana operativa:** < 48 h desde 24/12/2026 01:35 UTC, hasta 26/12/2026 01:35 UTC · vigente: quedan 47,3 h.
- **Aceleración al detectar:** cambio m5 -20,3% · h1 -29,6% · h24 +43% · volumen m5/h1 0,27 · edad del par 37,1 h.
- **Precio de entrada** (alerta): $0,0001617.
- **Consulta 24/12/2026 02:14 UTC:** $0,0001614 (-0,2% vs la entrada).
- **Métrica dual de este activo:** n/d (sin consulta de velas).
- **Duración histórica de eventos similares** (aciertos primarios del legado v7.1, n = 38 de 75 con velas, medianas): máximo +113% · mínimo posterior -99,6% · último precio a 48 h -99,5%.

---

## 📚 7. Fuentes verificables

- **Registro de la detección:** `02_Analisis/alerts/alert_6n6cTtJYF2o3PfhQhZ1gwLJvvq3NgLVWkZNphupypump_2026-12-24_013503.json` · blob `7cf24483b1f7ca247bb93e36d53352c8f73766de` · commit `a296aee` (2026-12-24T02:07:13Z)
- **Alerta:** `02_Analisis/alerts/_all_alerts.json`, timestamp `2026-12-24_013503`, status `active_tracking`.
- **Consultas:**
  - DexScreener (vía script_82): https://api.dexscreener.com/latest/dex/tokens/6n6cTtJYF2o3PfhQhZ1gwLJvvq3NgLVWkZNphupypump · registro · 24/12/2026 01:35 UTC
  - DexScreener: https://api.dexscreener.com/latest/dex/tokens/6n6cTtJYF2o3PfhQhZ1gwLJvvq3NgLVWkZNphupypump · HTTP 200 · 24/12/2026 02:14 UTC
  - RugCheck: https://api.rugcheck.xyz/v1/tokens/6n6cTtJYF2o3PfhQhZ1gwLJvvq3NgLVWkZNphupypump/report · HTTP 200 · 24/12/2026 02:14 UTC
  - GoPlus: https://api.gopluslabs.io/api/v1/solana/token_security?contract_addresses=6n6cTtJYF2o3PfhQhZ1gwLJvvq3NgLVWkZNphupypump · HTTP 200 · 24/12/2026 02:14 UTC
  - GeckoTerminal (velas 1 h): https://api.geckoterminal.com/api/v2/networks/solana/pools/AR7uKw36mnkoQKTn4rgHPUqWnwzPZsymo2DRb6WaESPd/ohlcv/hour?limit=1000 · HTTP 200 · 24/12/2026 02:14 UTC
  - CoinGecko (ficha por contrato): https://api.coingecko.com/api/v3/coins/solana/contract/6n6cTtJYF2o3PfhQhZ1gwLJvvq3NgLVWkZNphupypump · HTTP 200 · 24/12/2026 02:14 UTC
  - Binance (data-api): https://data-api.binance.vision/api/v3/exchangeInfo?symbol=GRINCHUSDT · HTTP 400 · 24/12/2026 02:14 UTC
  - Coinbase (API pública): https://api.exchange.coinbase.com/products/GRINCH-USD · HTTP 404 · 24/12/2026 02:14 UTC
- **Consistencia entre fuentes** (diferencia relativa):
  - Liquidez DexScreener vs RugCheck: $30.225 vs $32.103 → 5,85%
  - Precio DexScreener vs último cierre 1 h de GeckoTerminal: $0,0001614 vs $0,0001651 → 2,21%
- **Auditar el score** (desde la raíz del repo; reloj fijado en el momento de la detección):

  ```bash
  python -c "import json,importlib.util as u;from unittest import mock;s=u.spec_from_file_location('s82','04_Config/scripts/script_82_final_detection.py');m=u.module_from_spec(s);s.loader.exec_module(m);d=json.load(open('02_Analisis/alerts/alert_6n6cTtJYF2o3PfhQhZ1gwLJvvq3NgLVWkZNphupypump_2026-12-24_013503.json',encoding='utf-8'));d=d.get('6n6cTtJYF2o3PfhQhZ1gwLJvvq3NgLVWkZNphupypump',d);p=mock.patch('time.time',return_value=1798076103);p.start();print(m.SCORING_VERSION,m.score_token(d['token'],d.get('dexscreener')))"
  ```

- **Regenerar este dossier:** `python 04_Config/scripts/script_113_dossier_builder.py --mint 6n6cTtJYF2o3PfhQhZ1gwLJvvq3NgLVWkZNphupypump --chain solana --stdout`
- **Métrica dual de todas las alertas en sombra:** `python 04_Config/scripts/monitor_shadow.py`
- **Dossier:** versión 1.0 · armado 24/12/2026 02:14 UTC · modo live · huella de los datos de entrada (SHA-256 de `inputs` del .json): `6e71c5e0a5d4a336…`
