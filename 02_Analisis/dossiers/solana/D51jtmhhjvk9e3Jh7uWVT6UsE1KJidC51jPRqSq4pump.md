# Quantum Doge (QOGE) — dossier

🎴 Memecoin en Solana (lanzada en pump.fun, migrada a pumpswap) · precio $0,000003904 · liquidez $4.056 · mcap $3.904 (al detectar)  
Detectado el 10/12/2026 07:51 UTC por: WS score alto, MCap bajo, Volumen alto (score 66, scorer 7.2.1+early-0.2)  
Cómo adquirirlo: Phantom → Jupiter · slippage 10%  
Ventana de la señal: hasta el 12/12/2026 07:51 UTC (< 48 h) · vigente: quedan 34,5 h  
Material educativo y documentación del método. No es asesoría financiera.  

---

## 🛒 1. Cómo adquirir QOGE

Estudio de cómo se adquiere QOGE, con los datos de su par.

**Ruta en Solana:** Phantom (https://phantom.app) o Solflare (https://solflare.com) → fondear con SOL o USDC → Jupiter (https://jup.ag) · alternativas: Raydium (https://raydium.io), Orca (https://www.orca.so)

La liquidez principal está en **pumpswap**; un agregador como Jupiter enruta la orden hacia ese pool.

Ruta por exchange centralizado: no cotiza en Binance ni en Coinbase (consulta 10/12/2026 21:23 UTC; CoinGecko sin ficha para este contrato).

### 1.1 Estudio de liquidez del par

| Momento | Pool principal | Liquidez (L) | Slippage sugerido | Impacto $100 | Impacto $1.000 | Impacto $10.000 | Orden con prima 1% | Orden con prima 3% |
|---|---|---|---|---|---|---|---|---|
| al detectar · 10/12/2026 07:51 UTC | pumpswap `EmH5x9y…T3LL` | $4.056 | 10% | 4,931% | 49,309% | 493,089% | $20 | $61 |
| consulta 10/12/2026 21:23 UTC | pumpswap `EmH5x9y…T3LL` | $3.204 | 10% | 6,241% | 62,413% | 624,134% | $16 | $48 |

Modelo: pool de producto constante sin comisiones, con la mitad de L del lado cotizado. La prima del precio promedio de ejecución sobre el spot es **2Δ/L**; el tamaño con prima x es **Δ = x·L/2**. Un agregador puede repartir la orden entre pools. Sin L conocida (bonding curve), el monto exacto lo muestra el DEX. Slippage por tramo de L [H, doc 24 §1.2].

### 1.2 Pasos

1. Instalar la wallet: Phantom (https://phantom.app) o Solflare (https://solflare.com)
2. Fondearla con SOL o USDC, comprados en Binance, Coinbase o Kraken y enviados a la dirección de la wallet. Dejar un resto de SOL para las comisiones de red
3. Conectar la wallet a Jupiter (https://jup.ag); la liquidez principal está en pumpswap
4. Pegar el mint y verificar que coincide carácter por carácter: `D51jtmhhjvk9e3Jh7uWVT6UsE1KJidC51jPRqSq4pump`
5. Configurar el slippage: 10% (liquidez $3.204, consulta 10/12/2026 21:23 UTC)
6. Verificar el contrato en Solscan (https://solscan.io/token/D51jtmhhjvk9e3Jh7uWVT6UsE1KJidC51jPRqSq4pump) y el par en DexScreener (https://dexscreener.com/solana/EmH5x9y6JZVZWzBHcNiF9tBrWz4hhNKNpuWdb2gsT3LL); mint authority / freeze authority: revocada / revocada · holders 2.327 · top-10 95,72% (consulta 10/12/2026 21:23 UTC)
7. Ejecutar el swap
8. Confirmar la transacción en Solscan. Si el token no aparece en la wallet, agregarlo pegando el mint

### 1.3 Verificación previa

- Contrato en Solscan: https://solscan.io/token/D51jtmhhjvk9e3Jh7uWVT6UsE1KJidC51jPRqSq4pump
- Par en DexScreener: https://dexscreener.com/solana/EmH5x9y6JZVZWzBHcNiF9tBrWz4hhNKNpuWdb2gsT3LL
- Página del lanzamiento (pump.fun): https://pump.fun/coin/D51jtmhhjvk9e3Jh7uWVT6UsE1KJidC51jPRqSq4pump
- Datos para comparar: mint authority / freeze authority: revocada / revocada · holders 2.327 · top-10 95,72% (consulta 10/12/2026 21:23 UTC)
- [P] enlaces de swap con el par precargado: pendientes de verificación manual de Dirección (doc 24 §1.5); hasta entonces, sitio oficial + mint para pegar

---

## 📊 2. Identificación del activo

| Campo | Valor | Fuente / momento |
|---|---|---|
| Nombre / symbol | Quantum Doge / QOGE | registro de la detección (trending) |
| Mint / contrato | `D51jtmhhjvk9e3Jh7uWVT6UsE1KJidC51jPRqSq4pump` | registro de la detección |
| Chain / DEX / par | Solana / pumpswap / `EmH5x9y6JZVZWzBHcNiF9tBrWz4hhNKNpuWdb2gsT3LL` | DexScreener, al detectar (10 par(es) en la consulta 10/12/2026 21:23 UTC) |
| Deployer | `FEz8C1Y5ttNxqYsFdVDpFMRbgbYYcjcWD4PUKrxC9R5Q` | RugCheck `creator` |
| Par creado | 10/12/2026 04:23 UTC | DexScreener `pairCreatedAt` |
| Edad del par al detectar / al alertar / ahora | 3,5 h / 3,5 h / 17,0 h | cálculo con `pairCreatedAt` |
| Mint / freeze authority | revocada / revocada | RugCheck y GoPlus, consulta 10/12/2026 21:23 UTC |
| Holders / top-10 | 2.327 / 95,72% | RugCheck `totalHolders` y suma de `topHolders[:10].pct`, consulta 10/12/2026 21:23 UTC |
| Holders efectivos del top-10 | 1,2 | (Σp)² / Σp² sobre el top-10 de RugCheck: 10 = los diez con el mismo peso; 1 = uno concentra todo |
| Liquidez bloqueada | pump_fun_amm 100%; meteoraDlmm 0%; meteora_damm_v2 0% | RugCheck `markets[].lp.lpLockedPct`, consulta 10/12/2026 21:23 UTC |
| Etiquetas de RugCheck | «Low Liquidity» | RugCheck `risks[].name` (texto de la fuente), consulta 10/12/2026 21:23 UTC |
| Links | DexScreener: https://dexscreener.com/solana/EmH5x9y6JZVZWzBHcNiF9tBrWz4hhNKNpuWdb2gsT3LL · Solscan: https://solscan.io/token/D51jtmhhjvk9e3Jh7uWVT6UsE1KJidC51jPRqSq4pump · pump.fun: https://pump.fun/coin/D51jtmhhjvk9e3Jh7uWVT6UsE1KJidC51jPRqSq4pump · web / Telegram / X: no publicados en DexScreener | consulta 10/12/2026 21:23 UTC |

---

## 🧬 3. Naturaleza del activo

- **Tipo:** Memecoin (grupo a: memecoins micro-cap, doc 23) · origen: lanzada en pump.fun, migrada a pumpswap
- **Categoría / narrativa:** n/d (CoinGecko sin ficha para este contrato; sin narrativa en el registro curado)
- **Qué promete / qué representa:** sin descripción publicada (RugCheck `fileMeta.description` (metadata del token), consulta 10/12/2026 21:23 UTC)
- **Historia:**
  - Par creado el 10/12/2026 04:23 UTC (DexScreener `pairCreatedAt`).
  - Detectado el 10/12/2026 07:51 UTC, con el par a 3,5 h de creado: precio $0,000003904, mcap $3.904, liquidez $4.056.
  - Velas de 1 h de GeckoTerminal (18, desde 10/12/2026 04:00 UTC): apertura $0,00004581 · máximo $0,0002942 (10/12/2026 05:00 UTC) · mínimo $0,000002516 (10/12/2026 20:00 UTC) · último cierre $0,000002833.
  - En la consulta 10/12/2026 21:23 UTC: precio $0,000002838, liquidez $3.204, FDV $2.839.

---

## 🔬 4. Método científico aplicado

**Score:** suma de componentes de `script_82.score_token`, recortada a 0–100. Registrado con el scorer **7.2.1+early-0.2**; vigente: **7.2.1**. Tabla de componentes: Anexo C del doc 24.

**Datos de entrada** (DexScreener vía script_82, al detectar: 10/12/2026 07:51 UTC):

| Dato | Valor |
|---|---|
| Precio | $0,000003904 |
| Liquidez | $4.056 |
| MCap | $3.904 |
| Volumen 24 h | $695.551 |
| Cambio 24 h | -92% |
| Cambio m5 / h1 | +1,3% / -32,9% |
| Volumen m5 / h1 | $2 / $994 |
| Trades m5 (compras / ventas) | 2 / 1 |
| Edad del par | 3,5 h |
| Score del feed (WS) | 78 |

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

Desglose reconstruido desde los motivos registrados; suma 66 = score registrado 66 [V].

| Componente | Condición | Valor observado | Puntos |
|---|---|---|---|
| Score del feed | score WS × 0,3 | WS 78 × 0,3 | +23,5 |
| MCap | < $50K | $3.904 | +0 |
| Volumen 24 h | ≥ $100K | $695.551 | +15 |
| Buy pressure m5 | > 60% (par maduro) | 67% | +25 |
| Edge temprano | edad < 4 h (par maduro) | edad 3,5 h | +8 |
| Liquidez | < $20K | $4.056 | +0 |
| Cambio 24 h | ≤ −30% | -92% | -5 |
| **Total** | recortado a 0–100 |  | **66** |

**Recalculado con el scorer vigente 7.2.1** sobre los mismos datos (reloj fijado en 2026-12-10T07:51:59+00:00, sin estado previo): **66** · motivos: WS score alto, MCap bajo, Volumen alto, Buy pressure >60%, Edge temprano (<4h), Liquidez baja, Dump 24h.

**Población** (scorer 7.2.1, 02_Analisis/shadow_v4/_accumulated.json): 124 de 48.108 tokens analizados (0,26%) quedan ≥ 56. Con score 66, este activo queda en el percentil 99,8 de esa población.
**Baseline de la primaria:** 10,5% (tasa de la población sin filtro, doc 22 §1.1).

---

## ⏱️ 6. Vigencia estimada

- **Ventana operativa:** < 48 h desde 10/12/2026 07:51 UTC, hasta 12/12/2026 07:51 UTC · vigente: quedan 34,5 h.
- **Aceleración al detectar:** cambio m5 +1,3% · h1 -32,9% · h24 -92% · volumen m5/h1 0,00 · edad del par 3,5 h.
- **Precio de entrada** (alerta): $0,000003904.
- **Consulta 10/12/2026 21:23 UTC:** $0,000002838 (-27,3% vs la entrada).
- **Métrica dual de este activo:** n/d (sin consulta de velas).
- **Duración histórica de eventos similares** (aciertos primarios del legado v7.1, n = 38 de 75 con velas, medianas): máximo +113% · mínimo posterior -99,6% · último precio a 48 h -99,5%.

---

## 📚 7. Fuentes verificables

- **Registro de la detección:** `02_Analisis/alerts/alert_D51jtmhhjvk9e3Jh7uWVT6UsE1KJidC51jPRqSq4pump_2026-12-10_075159.json` · blob `7b9471d5bb8acb33e21629bd7d9b03387a601e99` · commit `202c7a6` (2026-12-10T20:57:50Z)
- **Alerta:** `02_Analisis/alerts/_all_alerts.json`, timestamp `2026-12-10_075159`, status `active_tracking`.
- **Consultas:**
  - DexScreener (vía script_82): https://api.dexscreener.com/latest/dex/tokens/D51jtmhhjvk9e3Jh7uWVT6UsE1KJidC51jPRqSq4pump · registro · 10/12/2026 07:51 UTC
  - DexScreener: https://api.dexscreener.com/latest/dex/tokens/D51jtmhhjvk9e3Jh7uWVT6UsE1KJidC51jPRqSq4pump · HTTP 200 · 10/12/2026 21:23 UTC
  - RugCheck: https://api.rugcheck.xyz/v1/tokens/D51jtmhhjvk9e3Jh7uWVT6UsE1KJidC51jPRqSq4pump/report · HTTP 200 · 10/12/2026 21:23 UTC
  - GoPlus: https://api.gopluslabs.io/api/v1/solana/token_security?contract_addresses=D51jtmhhjvk9e3Jh7uWVT6UsE1KJidC51jPRqSq4pump · HTTP 200 · 10/12/2026 21:23 UTC
  - GeckoTerminal (velas 1 h): https://api.geckoterminal.com/api/v2/networks/solana/pools/EmH5x9y6JZVZWzBHcNiF9tBrWz4hhNKNpuWdb2gsT3LL/ohlcv/hour?limit=1000 · HTTP 200 · 10/12/2026 21:23 UTC
  - CoinGecko (ficha por contrato): https://api.coingecko.com/api/v3/coins/solana/contract/D51jtmhhjvk9e3Jh7uWVT6UsE1KJidC51jPRqSq4pump · HTTP 404 · 10/12/2026 21:23 UTC
  - Binance (data-api): https://data-api.binance.vision/api/v3/exchangeInfo?symbol=QOGEUSDT · HTTP 400 · 10/12/2026 21:23 UTC
  - Coinbase (API pública): https://api.exchange.coinbase.com/products/QOGE-USD · HTTP 404 · 10/12/2026 21:23 UTC
- **Consistencia entre fuentes** (diferencia relativa):
  - Liquidez DexScreener vs RugCheck: $3.204 vs $3.334 → 3,88%
  - Precio DexScreener vs último cierre 1 h de GeckoTerminal: $0,000002838 vs $0,000002833 → 0,17%
- **Auditar el score** (desde la raíz del repo; reloj fijado en el momento de la detección):

  ```bash
  python -c "import json,importlib.util as u;from unittest import mock;s=u.spec_from_file_location('s82','04_Config/scripts/script_82_final_detection.py');m=u.module_from_spec(s);s.loader.exec_module(m);d=json.load(open('02_Analisis/alerts/alert_D51jtmhhjvk9e3Jh7uWVT6UsE1KJidC51jPRqSq4pump_2026-12-10_075159.json',encoding='utf-8'));d=d.get('D51jtmhhjvk9e3Jh7uWVT6UsE1KJidC51jPRqSq4pump',d);p=mock.patch('time.time',return_value=1796889119);p.start();print(m.SCORING_VERSION,m.score_token(d['token'],d.get('dexscreener')))"
  ```

- **Regenerar este dossier:** `python 04_Config/scripts/script_113_dossier_builder.py --mint D51jtmhhjvk9e3Jh7uWVT6UsE1KJidC51jPRqSq4pump --chain solana --stdout`
- **Métrica dual de todas las alertas en sombra:** `python 04_Config/scripts/monitor_shadow.py`
- **Dossier:** versión 1.0 · armado 10/12/2026 21:23 UTC · modo live · huella de los datos de entrada (SHA-256 de `inputs` del .json): `a14e609ab68b414d…`
