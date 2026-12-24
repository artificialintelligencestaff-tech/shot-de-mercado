# ZecTerminal (ZECT) — dossier

🎴 Memecoin en Solana (lanzada en pump.fun, migrada a pumpswap) · precio $0,0001663 · liquidez $36.805 · mcap $165.159 (al detectar)  
Detectado el 24/12/2026 16:08 UTC por: WS score alto, MCap > $100K, Volumen alto (score 84, scorer 7.2.1+early-0.2)  
Cómo adquirirlo: Phantom → Jupiter · slippage 10%  
Ventana de la señal: hasta el 26/12/2026 16:08 UTC (< 48 h) · vigente: quedan 42,7 h  
Material educativo y documentación del método. No es asesoría financiera.  

---

## 🛒 1. Cómo adquirir ZECT

Estudio de cómo se adquiere ZECT, con los datos de su par.

**Ruta en Solana:** Phantom (https://phantom.app) o Solflare (https://solflare.com) → fondear con SOL o USDC → Jupiter (https://jup.ag) · alternativas: Raydium (https://raydium.io), Orca (https://www.orca.so)

La liquidez principal está en **pumpswap**; un agregador como Jupiter enruta la orden hacia ese pool.

Ruta por exchange centralizado: no cotiza en Binance ni en Coinbase (consulta 24/12/2026 21:26 UTC; CoinGecko sin ficha para este contrato).

### 1.1 Estudio de liquidez del par

| Momento | Pool principal | Liquidez (L) | Slippage sugerido | Impacto $100 | Impacto $1.000 | Impacto $10.000 | Orden con prima 1% | Orden con prima 3% |
|---|---|---|---|---|---|---|---|---|
| al detectar · 24/12/2026 16:08 UTC | pumpswap `BD78xDv…B5mF` | $36.805 | 10% | 0,543% | 5,434% | 54,340% | $184 | $552 |
| consulta 24/12/2026 21:25 UTC | pumpswap `BD78xDv…B5mF` | $41.018 | 10% | 0,488% | 4,876% | 48,759% | $205 | $615 |

Modelo: pool de producto constante sin comisiones, con la mitad de L del lado cotizado. La prima del precio promedio de ejecución sobre el spot es **2Δ/L**; el tamaño con prima x es **Δ = x·L/2**. Un agregador puede repartir la orden entre pools. Sin L conocida (bonding curve), el monto exacto lo muestra el DEX. Slippage por tramo de L [H, doc 24 §1.2].

### 1.2 Pasos

1. Instalar la wallet: Phantom (https://phantom.app) o Solflare (https://solflare.com)
2. Fondearla con SOL o USDC, comprados en Binance, Coinbase o Kraken y enviados a la dirección de la wallet. Dejar un resto de SOL para las comisiones de red
3. Conectar la wallet a Jupiter (https://jup.ag); la liquidez principal está en pumpswap
4. Pegar el mint y verificar que coincide carácter por carácter: `699K4kfFvvbn3yFgEt8UgXLBRrvqT2udut1JLCcKpump`
5. Configurar el slippage: 10% (liquidez $41.018, consulta 24/12/2026 21:25 UTC)
6. Verificar el contrato en Solscan (https://solscan.io/token/699K4kfFvvbn3yFgEt8UgXLBRrvqT2udut1JLCcKpump) y el par en DexScreener (https://dexscreener.com/solana/BD78xDvYTnxaGBCyttGisNMY6pmz5kdMTuZvDLQiB5mF); mint authority / freeze authority: revocada / revocada · holders 4.466 · top-10 35,27% (consulta 24/12/2026 21:25 UTC)
7. Ejecutar el swap
8. Confirmar la transacción en Solscan. Si el token no aparece en la wallet, agregarlo pegando el mint

### 1.3 Verificación previa

- Contrato en Solscan: https://solscan.io/token/699K4kfFvvbn3yFgEt8UgXLBRrvqT2udut1JLCcKpump
- Par en DexScreener: https://dexscreener.com/solana/BD78xDvYTnxaGBCyttGisNMY6pmz5kdMTuZvDLQiB5mF
- Página del lanzamiento (pump.fun): https://pump.fun/coin/699K4kfFvvbn3yFgEt8UgXLBRrvqT2udut1JLCcKpump
- Datos para comparar: mint authority / freeze authority: revocada / revocada · holders 4.466 · top-10 35,27% (consulta 24/12/2026 21:25 UTC)
- [P] enlaces de swap con el par precargado: pendientes de verificación manual de Dirección (doc 24 §1.5); hasta entonces, sitio oficial + mint para pegar

---

## 📊 2. Identificación del activo

| Campo | Valor | Fuente / momento |
|---|---|---|
| Nombre / symbol | ZecTerminal / ZECT | registro de la detección (trending) |
| Mint / contrato | `699K4kfFvvbn3yFgEt8UgXLBRrvqT2udut1JLCcKpump` | registro de la detección |
| Chain / DEX / par | Solana / pumpswap / `BD78xDvYTnxaGBCyttGisNMY6pmz5kdMTuZvDLQiB5mF` | DexScreener, al detectar (22 par(es) en la consulta 24/12/2026 21:25 UTC) |
| Deployer | `CgK8J8LGkMisxbfXWaScL7kojL6b9b6p2qM6SRmh5Ueb` | RugCheck `creator` |
| Par creado | 24/12/2026 09:06 UTC | DexScreener `pairCreatedAt` |
| Edad del par al detectar / al alertar / ahora | 7,0 h / 7,0 h / 12,3 h | cálculo con `pairCreatedAt` |
| Mint / freeze authority | revocada / revocada | RugCheck y GoPlus, consulta 24/12/2026 21:25 UTC |
| Holders / top-10 | 4.466 / 35,27% | RugCheck `totalHolders` y suma de `topHolders[:10].pct`, consulta 24/12/2026 21:25 UTC |
| Holders efectivos del top-10 | 6,4 | (Σp)² / Σp² sobre el top-10 de RugCheck: 10 = los diez con el mismo peso; 1 = uno concentra todo |
| Liquidez bloqueada | pump_fun_amm 100%; meteoraDlmm 0%; meteora_damm_v2 0%; meteoraDlmm 0%; orca 0% | RugCheck `markets[].lp.lpLockedPct`, consulta 24/12/2026 21:25 UTC |
| Etiquetas de RugCheck | ninguna | RugCheck `risks[].name` (texto de la fuente), consulta 24/12/2026 21:25 UTC |
| Links | DexScreener: https://dexscreener.com/solana/BD78xDvYTnxaGBCyttGisNMY6pmz5kdMTuZvDLQiB5mF · Solscan: https://solscan.io/token/699K4kfFvvbn3yFgEt8UgXLBRrvqT2udut1JLCcKpump · pump.fun: https://pump.fun/coin/699K4kfFvvbn3yFgEt8UgXLBRrvqT2udut1JLCcKpump · web: https://zecterminal.fun · web: https://zecterminal.fun/zect · web: https://zecterminal.fun/stake · web: https://zecterminal.fun/perps · twitter: https://x.com/zecterminalfun | consulta 24/12/2026 21:25 UTC |

---

## 🧬 3. Naturaleza del activo

- **Tipo:** Memecoin (grupo a: memecoins micro-cap, doc 23) · origen: lanzada en pump.fun, migrada a pumpswap
- **Categoría / narrativa:** n/d (CoinGecko sin ficha para este contrato; sin narrativa en el registro curado)
- **Qué promete / qué representa:** sin descripción publicada (RugCheck `fileMeta.description` (metadata del token), consulta 24/12/2026 21:25 UTC)
- **Historia:**
  - Par creado el 24/12/2026 09:06 UTC (DexScreener `pairCreatedAt`).
  - Detectado el 24/12/2026 16:08 UTC, con el par a 7,0 h de creado: precio $0,0001663, mcap $165.159, liquidez $36.805.
  - Velas de 1 h de GeckoTerminal (13, desde 24/12/2026 09:00 UTC): apertura $0,0001028 · máximo $0,0004970 (24/12/2026 18:00 UTC) · mínimo $0,00004379 (24/12/2026 10:00 UTC) · último cierre $0,0002067.
  - En la consulta 24/12/2026 21:25 UTC: precio $0,0001984, liquidez $41.018, FDV $196.934.

---

## 🔬 4. Método científico aplicado

**Score:** suma de componentes de `script_82.score_token`, recortada a 0–100. Registrado con el scorer **7.2.1+early-0.2**; vigente: **7.2.1**. Tabla de componentes: Anexo C del doc 24.

**Datos de entrada** (DexScreener vía script_82, al detectar: 24/12/2026 16:08 UTC):

| Dato | Valor |
|---|---|
| Precio | $0,0001663 |
| Liquidez | $36.805 |
| MCap | $165.159 |
| Volumen 24 h | $667.114 |
| Cambio 24 h | +249% |
| Cambio m5 / h1 | +1,1% / -4,7% |
| Volumen m5 / h1 | $1.748 / $34.893 |
| Trades m5 (compras / ventas) | 28 / 23 |
| Edad del par | 7,0 h |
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

Desglose reconstruido desde los motivos registrados; suma 84 = score registrado 84 [V].

| Componente | Condición | Valor observado | Puntos |
|---|---|---|---|
| Score del feed | score WS × 0,3 | WS 65 × 0,3 | +19,5 |
| MCap | ≥ $100K | $165.159 | +15 |
| Volumen 24 h | ≥ $100K | $667.114 | +15 |
| Momentum | m5 > 0 y h1 > −5% (par maduro) | m5 +1,1% · h1 -4,7% | +10 |
| Volumen m5 | > $1K (par maduro) | $1.748 | +10 |
| Liquidez | ≥ $20K | $36.805 | +5 |
| Cambio 24 h | ≥ +50% | +249% | +10 |
| **Total** | recortado a 0–100 |  | **84** |

**Recalculado con el scorer vigente 7.2.1** sobre los mismos datos (reloj fijado en 2026-12-24T16:08:11+00:00, sin estado previo): **84** · motivos: WS score alto, MCap > $100K, Volumen alto, Momentum corto positivo, Volumen activo m5 (>$1K), Liquidez mínima, Pump 24h.

**Población** (scorer 7.2.1, 02_Analisis/shadow_v4/_accumulated.json): 143 de 48.921 tokens analizados (0,29%) quedan ≥ 56. Con score 84, este activo queda en el percentil 99,8 de esa población.
**Baseline de la primaria:** 10,5% (tasa de la población sin filtro, doc 22 §1.1).

---

## ⏱️ 6. Vigencia estimada

- **Ventana operativa:** < 48 h desde 24/12/2026 16:08 UTC, hasta 26/12/2026 16:08 UTC · vigente: quedan 42,7 h.
- **Aceleración al detectar:** cambio m5 +1,1% · h1 -4,7% · h24 +249% · volumen m5/h1 0,05 · edad del par 7,0 h.
- **Precio de entrada** (alerta): $0,0001663.
- **Consulta 24/12/2026 21:25 UTC:** $0,0001984 (+19,3% vs la entrada).
- **Métrica dual de este activo:** n/d (sin consulta de velas).
- **Duración histórica de eventos similares** (aciertos primarios del legado v7.1, n = 38 de 75 con velas, medianas): máximo +113% · mínimo posterior -99,6% · último precio a 48 h -99,5%.

---

## 📚 7. Fuentes verificables

- **Registro de la detección:** `02_Analisis/alerts/alert_699K4kfFvvbn3yFgEt8UgXLBRrvqT2udut1JLCcKpump_2026-12-24_160811.json` · blob `6b4dca93ddac9dab8ef1191f405efa7f7c6a0b16` · commit `690833d` (2026-12-24T21:16:57Z)
- **Archivo de la corrida:** `01_Datos_Crudos/final_detection/detection_2026-12-24_160239.json` · blob `f284b6fc883564c05b46c1bcee3a001e38160b85` · commit `690833d` (2026-12-24T21:16:57Z)
- **Alerta:** `02_Analisis/alerts/_all_alerts.json`, timestamp `2026-12-24_160811`, status `active_tracking`.
- **Consultas:**
  - DexScreener (vía script_82): https://api.dexscreener.com/latest/dex/tokens/699K4kfFvvbn3yFgEt8UgXLBRrvqT2udut1JLCcKpump · registro · 24/12/2026 16:08 UTC
  - DexScreener: https://api.dexscreener.com/latest/dex/tokens/699K4kfFvvbn3yFgEt8UgXLBRrvqT2udut1JLCcKpump · HTTP 200 · 24/12/2026 21:25 UTC
  - RugCheck: https://api.rugcheck.xyz/v1/tokens/699K4kfFvvbn3yFgEt8UgXLBRrvqT2udut1JLCcKpump/report · HTTP 200 · 24/12/2026 21:25 UTC
  - GoPlus: https://api.gopluslabs.io/api/v1/solana/token_security?contract_addresses=699K4kfFvvbn3yFgEt8UgXLBRrvqT2udut1JLCcKpump · HTTP 200 · 24/12/2026 21:25 UTC
  - GeckoTerminal (velas 1 h): https://api.geckoterminal.com/api/v2/networks/solana/pools/BD78xDvYTnxaGBCyttGisNMY6pmz5kdMTuZvDLQiB5mF/ohlcv/hour?limit=1000 · HTTP 200 · 24/12/2026 21:26 UTC
  - CoinGecko (ficha por contrato): https://api.coingecko.com/api/v3/coins/solana/contract/699K4kfFvvbn3yFgEt8UgXLBRrvqT2udut1JLCcKpump · HTTP 404 · 24/12/2026 21:26 UTC
  - Binance (data-api): https://data-api.binance.vision/api/v3/exchangeInfo?symbol=ZECTUSDT · HTTP 400 · 24/12/2026 21:26 UTC
  - Coinbase (API pública): https://api.exchange.coinbase.com/products/ZECT-USD · HTTP 404 · 24/12/2026 21:26 UTC
- **Consistencia entre fuentes** (diferencia relativa):
  - Liquidez DexScreener vs RugCheck: $41.018 vs $52.235 → 21,47%
  - Precio DexScreener vs último cierre 1 h de GeckoTerminal: $0,0001984 vs $0,0002067 → 4,00%
- **Auditar el score** (desde la raíz del repo; reloj fijado en el momento de la detección):

  ```bash
  python -c "import json,importlib.util as u;from unittest import mock;s=u.spec_from_file_location('s82','04_Config/scripts/script_82_final_detection.py');m=u.module_from_spec(s);s.loader.exec_module(m);d=json.load(open('02_Analisis/alerts/alert_699K4kfFvvbn3yFgEt8UgXLBRrvqT2udut1JLCcKpump_2026-12-24_160811.json',encoding='utf-8'));d=d.get('699K4kfFvvbn3yFgEt8UgXLBRrvqT2udut1JLCcKpump',d);p=mock.patch('time.time',return_value=1798128491);p.start();print(m.SCORING_VERSION,m.score_token(d['token'],d.get('dexscreener')))"
  ```

- **Regenerar este dossier:** `python 04_Config/scripts/script_113_dossier_builder.py --mint 699K4kfFvvbn3yFgEt8UgXLBRrvqT2udut1JLCcKpump --chain solana --stdout`
- **Métrica dual de todas las alertas en sombra:** `python 04_Config/scripts/monitor_shadow.py`
- **Dossier:** versión 1.0 · armado 24/12/2026 21:26 UTC · modo live · huella de los datos de entrada (SHA-256 de `inputs` del .json): `2d963d8a48d584ba…`
