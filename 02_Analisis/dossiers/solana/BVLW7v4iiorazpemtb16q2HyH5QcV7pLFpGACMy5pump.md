# QUANTPERP (QUANT) — dossier

🎴 Memecoin en Solana (lanzada en pump.fun, migrada a pumpswap) · precio $0,0005688 · liquidez $54.131 · mcap $561.732 (al detectar)  
Detectado el 29/12/2026 12:44 UTC por: WS score alto, MCap > $100K, Volumen masivo (score 100, scorer 7.2.1)  
Cómo adquirirlo: Phantom → Jupiter · slippage 5%  
Ventana de la señal: hasta el 31/12/2026 12:44 UTC (< 48 h) · vigente: quedan 48,0 h  
Material educativo y documentación del método. No es asesoría financiera.  

---

## 🛒 1. Cómo adquirir QUANT

Estudio de cómo se adquiere QUANT, con los datos de su par.

**Ruta en Solana:** Phantom (https://phantom.app) o Solflare (https://solflare.com) → fondear con SOL o USDC → Jupiter (https://jup.ag) · alternativas: Raydium (https://raydium.io), Orca (https://www.orca.so)

La liquidez principal está en **pumpswap**; un agregador como Jupiter enruta la orden hacia ese pool.

Ruta por exchange centralizado: no cotiza en Binance ni en Coinbase (consulta 29/12/2026 12:44 UTC; CoinGecko sin ficha para este contrato).

### 1.1 Estudio de liquidez del par

| Momento | Pool principal | Liquidez (L) | Slippage sugerido | Impacto $100 | Impacto $1.000 | Impacto $10.000 | Orden con prima 1% | Orden con prima 3% |
|---|---|---|---|---|---|---|---|---|
| al detectar · 29/12/2026 12:44 UTC | pumpswap `5YsKTWH…EvoQ` | $54.131 | 5% | 0,369% | 3,695% | 36,947% | $271 | $812 |
| consulta 29/12/2026 12:44 UTC | pumpswap `5YsKTWH…EvoQ` | $53.417 | 5% | 0,374% | 3,744% | 37,441% | $267 | $801 |

Modelo: pool de producto constante sin comisiones, con la mitad de L del lado cotizado. La prima del precio promedio de ejecución sobre el spot es **2Δ/L**; el tamaño con prima x es **Δ = x·L/2**. Un agregador puede repartir la orden entre pools. Sin L conocida (bonding curve), el monto exacto lo muestra el DEX. Slippage por tramo de L [H, doc 24 §1.2].

### 1.2 Pasos

1. Instalar la wallet: Phantom (https://phantom.app) o Solflare (https://solflare.com)
2. Fondearla con SOL o USDC, comprados en Binance, Coinbase o Kraken y enviados a la dirección de la wallet. Dejar un resto de SOL para las comisiones de red
3. Conectar la wallet a Jupiter (https://jup.ag); la liquidez principal está en pumpswap
4. Pegar el mint y verificar que coincide carácter por carácter: `BVLW7v4iiorazpemtb16q2HyH5QcV7pLFpGACMy5pump`
5. Configurar el slippage: 5% (liquidez $53.417, consulta 29/12/2026 12:44 UTC)
6. Verificar el contrato en Solscan (https://solscan.io/token/BVLW7v4iiorazpemtb16q2HyH5QcV7pLFpGACMy5pump) y el par en DexScreener (https://dexscreener.com/solana/5YsKTWHSmY5LkgpPk6wF4KJzJUXjDsezHCB5bhAJEvoQ); mint authority / freeze authority: revocada / revocada · holders 8.249 · top-10 20,15% (consulta 29/12/2026 12:44 UTC)
7. Ejecutar el swap
8. Confirmar la transacción en Solscan. Si el token no aparece en la wallet, agregarlo pegando el mint

### 1.3 Verificación previa

- Contrato en Solscan: https://solscan.io/token/BVLW7v4iiorazpemtb16q2HyH5QcV7pLFpGACMy5pump
- Par en DexScreener: https://dexscreener.com/solana/5YsKTWHSmY5LkgpPk6wF4KJzJUXjDsezHCB5bhAJEvoQ
- Página del lanzamiento (pump.fun): https://pump.fun/coin/BVLW7v4iiorazpemtb16q2HyH5QcV7pLFpGACMy5pump
- Datos para comparar: mint authority / freeze authority: revocada / revocada · holders 8.249 · top-10 20,15% (consulta 29/12/2026 12:44 UTC)
- [P] enlaces de swap con el par precargado: pendientes de verificación manual de Dirección (doc 24 §1.5); hasta entonces, sitio oficial + mint para pegar

---

## 📊 2. Identificación del activo

| Campo | Valor | Fuente / momento |
|---|---|---|
| Nombre / symbol | QUANTPERP / QUANT | registro de la detección (trending) |
| Mint / contrato | `BVLW7v4iiorazpemtb16q2HyH5QcV7pLFpGACMy5pump` | registro de la detección |
| Chain / DEX / par | Solana / pumpswap / `5YsKTWHSmY5LkgpPk6wF4KJzJUXjDsezHCB5bhAJEvoQ` | DexScreener, al detectar (30 par(es) en la consulta 29/12/2026 12:44 UTC) |
| Deployer | `6WKZCKrkV8wSVTaEsBrx2UABahZXxq6gyWLucJb8r5fz` | RugCheck `creator` |
| Par creado | 29/12/2026 06:25 UTC | DexScreener `pairCreatedAt` |
| Edad del par al detectar / al alertar / ahora | 6,3 h / 6,3 h / 6,3 h | cálculo con `pairCreatedAt` |
| Mint / freeze authority | revocada / revocada | RugCheck y GoPlus, consulta 29/12/2026 12:44 UTC |
| Holders / top-10 | 8.249 / 20,15% | RugCheck `totalHolders` y suma de `topHolders[:10].pct`, consulta 29/12/2026 12:44 UTC |
| Holders efectivos del top-10 | 7,6 | (Σp)² / Σp² sobre el top-10 de RugCheck: 10 = los diez con el mismo peso; 1 = uno concentra todo |
| Liquidez bloqueada | pump_fun_amm 100%; meteoraDlmm 0%; meteoraDlmm 0%; meteoraDlmm 0%; raydium_clmm 0%; orca 0% | RugCheck `markets[].lp.lpLockedPct`, consulta 29/12/2026 12:44 UTC |
| Etiquetas de RugCheck | ninguna | RugCheck `risks[].name` (texto de la fuente), consulta 29/12/2026 12:44 UTC |
| Links | DexScreener: https://dexscreener.com/solana/5YsKTWHSmY5LkgpPk6wF4KJzJUXjDsezHCB5bhAJEvoQ · Solscan: https://solscan.io/token/BVLW7v4iiorazpemtb16q2HyH5QcV7pLFpGACMy5pump · pump.fun: https://pump.fun/coin/BVLW7v4iiorazpemtb16q2HyH5QcV7pLFpGACMy5pump · web: https://quantperp.fun · twitter: https://x.com/quantperp | consulta 29/12/2026 12:44 UTC |

---

## 🧬 3. Naturaleza del activo

- **Tipo:** Memecoin (grupo a: memecoins micro-cap, doc 23) · origen: lanzada en pump.fun, migrada a pumpswap
- **Categoría / narrativa:** scanner multi-chain: grupo a (memecoins micro-cap, trending_pools de solana)
- **Qué promete / qué representa:** sin descripción publicada (RugCheck `fileMeta.description` (metadata del token), consulta 29/12/2026 12:44 UTC)
- **Historia:**
  - Par creado el 29/12/2026 06:25 UTC (DexScreener `pairCreatedAt`).
  - Detectado el 29/12/2026 12:44 UTC, con el par a 6,3 h de creado: precio $0,0005688, mcap $561.732, liquidez $54.131.
  - Velas de 1 h de GeckoTerminal (7, desde 29/12/2026 06:00 UTC): apertura $0,00002318 · máximo $0,0006796 (29/12/2026 12:00 UTC) · mínimo $0,00001536 (29/12/2026 06:00 UTC) · último cierre $0,0005597.
  - En la consulta 29/12/2026 12:44 UTC: precio $0,0005539, liquidez $53.417, FDV $547.079.

---

## 🔬 4. Método científico aplicado

**Score:** suma de componentes de `script_82.score_token`, recortada a 0–100. Registrado con el scorer **7.2.1**; vigente: **7.2.1**. Tabla de componentes: Anexo C del doc 24.

**Datos de entrada** (DexScreener vía script_82, al detectar: 29/12/2026 12:44 UTC):

| Dato | Valor |
|---|---|
| Precio | $0,0005688 |
| Liquidez | $54.131 |
| MCap | $561.732 |
| Volumen 24 h | $1.865.070 |
| Cambio 24 h | +1.993% |
| Cambio m5 / h1 | +1,5% / +39,2% |
| Volumen m5 / h1 | $9.029 / $119.756 |
| Trades m5 (compras / ventas) | 112 / 111 |
| Edad del par | 6,3 h |
| Score del feed (WS) | 72 |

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

Desglose reconstruido desde los motivos registrados; suma 100 = score registrado 100 [V].

| Componente | Condición | Valor observado | Puntos |
|---|---|---|---|
| Score del feed | score WS × 0,3 | WS 72 × 0,3 | +21,7 |
| MCap | ≥ $100K | $561.732 | +15 |
| Volumen 24 h | ≥ $1M | $1.865.070 | +20 |
| Momentum | m5 > 0 y h1 > 0 (par maduro) | m5 +1,5% · h1 +39,2% | +20 |
| Volumen m5 | > $1K (par maduro) | $9.029 | +10 |
| Liquidez | ≥ $50K | $54.131 | +10 |
| Cambio 24 h | ≥ +50% | +1.993% | +10 |
| Sobrecompra | cambio 24 h > 500% con liq/mcap ≥ 3% | +1.993% · liq/mcap 9,6% | +0 |
| **Total** | recortado a 0–100 |  | **100** |

**Recalculado con el scorer vigente 7.2.1** sobre los mismos datos (reloj fijado en 2026-12-29T12:44:36+00:00, sin estado previo): **100** · motivos: WS score alto, MCap > $100K, Volumen masivo, Momentum corto+medio positivo, Volumen activo m5 (>$1K), Liquidez decente, Pump 24h, SOBRECOMPRA MEDIA (>500%) + liq/mcap=9.6% >=3% (sin penalización).

**Población** (scorer 7.2.1, 02_Analisis/shadow_v4/_accumulated.json): 150 de 49.313 tokens analizados (0,30%) quedan ≥ 56. Con score 100, este activo queda en el percentil 99,9 de esa población.
**Baseline de la primaria:** 10,5% (tasa de la población sin filtro, doc 22 §1.1).

---

## ⏱️ 6. Vigencia estimada

- **Ventana operativa:** < 48 h desde 29/12/2026 12:44 UTC, hasta 31/12/2026 12:44 UTC · vigente: quedan 48,0 h.
- **Aceleración al detectar:** cambio m5 +1,5% · h1 +39,2% · h24 +1.993% · volumen m5/h1 0,08 · edad del par 6,3 h.
- **Precio de entrada** (alerta): $0,0005688.
- **Consulta 29/12/2026 12:44 UTC:** $0,0005539 (-2,6% vs la entrada).
- **Métrica dual de este activo:** n/d (sin consulta de velas).
- **Duración histórica de eventos similares** (aciertos primarios del legado v7.1, n = 38 de 75 con velas, medianas): máximo +113% · mínimo posterior -99,6% · último precio a 48 h -99,5%.

---

## 📚 7. Fuentes verificables

- **Registro de la detección:** `02_Analisis/alerts/alert_BVLW7v4iiorazpemtb16q2HyH5QcV7pLFpGACMy5pump_2026-12-29_124448.json` · blob `8b5e5ad3448d68b4f960b2bb60db41a37a285037` · commit pendiente (archivo sin commitear)
- **Archivo de la corrida:** `01_Datos_Crudos/final_detection/detection_2026-12-29_123934.json` · blob `6aa2541f8e7914fc3e28e21561f704d3e11e432f` · commit pendiente (archivo sin commitear)
- **Alerta:** `02_Analisis/alerts/_all_alerts.json`, timestamp `2026-12-29_124448`, status `active_tracking`.
- **Consultas:**
  - DexScreener (vía script_82): https://api.dexscreener.com/latest/dex/tokens/BVLW7v4iiorazpemtb16q2HyH5QcV7pLFpGACMy5pump · registro · 29/12/2026 12:44 UTC
  - DexScreener: https://api.dexscreener.com/latest/dex/tokens/BVLW7v4iiorazpemtb16q2HyH5QcV7pLFpGACMy5pump · HTTP 200 · 29/12/2026 12:44 UTC
  - RugCheck: https://api.rugcheck.xyz/v1/tokens/BVLW7v4iiorazpemtb16q2HyH5QcV7pLFpGACMy5pump/report · HTTP 200 · 29/12/2026 12:44 UTC
  - GoPlus: https://api.gopluslabs.io/api/v1/solana/token_security?contract_addresses=BVLW7v4iiorazpemtb16q2HyH5QcV7pLFpGACMy5pump · HTTP 200 · 29/12/2026 12:44 UTC
  - GeckoTerminal (velas 1 h): https://api.geckoterminal.com/api/v2/networks/solana/pools/5YsKTWHSmY5LkgpPk6wF4KJzJUXjDsezHCB5bhAJEvoQ/ohlcv/hour?limit=1000 · HTTP 200 · 29/12/2026 12:44 UTC
  - CoinGecko (ficha por contrato): https://api.coingecko.com/api/v3/coins/solana/contract/BVLW7v4iiorazpemtb16q2HyH5QcV7pLFpGACMy5pump · HTTP 404 · 29/12/2026 12:44 UTC
  - Binance (data-api): https://data-api.binance.vision/api/v3/exchangeInfo?symbol=QUANTUSDT · HTTP 400 · 29/12/2026 12:44 UTC
  - Coinbase (API pública): https://api.exchange.coinbase.com/products/QUANT-USD · HTTP 404 · 29/12/2026 12:44 UTC
- **Consistencia entre fuentes** (diferencia relativa):
  - Liquidez DexScreener vs RugCheck: $53.417 vs $106.145 → 49,68%
  - Precio DexScreener vs último cierre 1 h de GeckoTerminal: $0,0005539 vs $0,0005597 → 1,04%
- **Auditar el score** (desde la raíz del repo; reloj fijado en el momento de la detección):

  ```bash
  python -c "import json,importlib.util as u;from unittest import mock;s=u.spec_from_file_location('s82','04_Config/scripts/script_82_final_detection.py');m=u.module_from_spec(s);s.loader.exec_module(m);d=json.load(open('02_Analisis/alerts/alert_BVLW7v4iiorazpemtb16q2HyH5QcV7pLFpGACMy5pump_2026-12-29_124448.json',encoding='utf-8'));d=d.get('BVLW7v4iiorazpemtb16q2HyH5QcV7pLFpGACMy5pump',d);p=mock.patch('time.time',return_value=1798548276);p.start();print(m.SCORING_VERSION,m.score_token(d['token'],d.get('dexscreener')))"
  ```

- **Regenerar este dossier:** `python 04_Config/scripts/script_113_dossier_builder.py --mint BVLW7v4iiorazpemtb16q2HyH5QcV7pLFpGACMy5pump --chain solana --stdout`
- **Métrica dual de todas las alertas en sombra:** `python 04_Config/scripts/monitor_shadow.py`
- **Dossier:** versión 1.0 · armado 29/12/2026 12:44 UTC · modo live · huella de los datos de entrada (SHA-256 de `inputs` del .json): `dc88289c2cfd2752…`
