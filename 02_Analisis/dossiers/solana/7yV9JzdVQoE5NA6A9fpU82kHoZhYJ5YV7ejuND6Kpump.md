# 像素谷 (pixel) — dossier

🎴 Memecoin en Solana (lanzada en pump.fun, migrada a pumpswap) · precio $0,0003452 · liquidez $38.246 · mcap $345.237 (al detectar)  
Detectado el 18/12/2026 09:07 UTC por: WS score alto, MCap > $100K, Volumen alto (score 75, scorer 7.2.1)  
Cómo adquirirlo: Phantom → Jupiter · slippage 10%  
Ventana de la señal: hasta el 20/12/2026 09:08 UTC (< 48 h) · vigente: quedan 48,0 h  
Material educativo y documentación del método. No es asesoría financiera.  

---

## 🛒 1. Cómo adquirir pixel

Estudio de cómo se adquiere pixel, con los datos de su par.

**Ruta en Solana:** Phantom (https://phantom.app) o Solflare (https://solflare.com) → fondear con SOL o USDC → Jupiter (https://jup.ag) · alternativas: Raydium (https://raydium.io), Orca (https://www.orca.so)

La liquidez principal está en **pumpswap**; un agregador como Jupiter enruta la orden hacia ese pool.

Ruta por exchange centralizado: no cotiza en Binance ni en Coinbase (consulta 18/12/2026 09:08 UTC; CoinGecko sin ficha para este contrato). Binance tiene un par PIXELUSDT, pero CoinGecko no lo vincula a este contrato (puede ser otro token con el mismo símbolo): no se enlaza.

### 1.1 Estudio de liquidez del par

| Momento | Pool principal | Liquidez (L) | Slippage sugerido | Impacto $100 | Impacto $1.000 | Impacto $10.000 | Orden con prima 1% | Orden con prima 3% |
|---|---|---|---|---|---|---|---|---|
| al detectar · 18/12/2026 09:07 UTC | pumpswap `HEfCgvr…W1xT` | $38.246 | 10% | 0,523% | 5,229% | 52,293% | $191 | $574 |
| consulta 18/12/2026 09:08 UTC | pumpswap `HEfCgvr…W1xT` | $38.506 | 10% | 0,519% | 5,194% | 51,940% | $193 | $578 |

Modelo: pool de producto constante sin comisiones, con la mitad de L del lado cotizado. La prima del precio promedio de ejecución sobre el spot es **2Δ/L**; el tamaño con prima x es **Δ = x·L/2**. Un agregador puede repartir la orden entre pools. Sin L conocida (bonding curve), el monto exacto lo muestra el DEX. Slippage por tramo de L [H, doc 24 §1.2].

### 1.2 Pasos

1. Instalar la wallet: Phantom (https://phantom.app) o Solflare (https://solflare.com)
2. Fondearla con SOL o USDC, comprados en Binance, Coinbase o Kraken y enviados a la dirección de la wallet. Dejar un resto de SOL para las comisiones de red
3. Conectar la wallet a Jupiter (https://jup.ag); la liquidez principal está en pumpswap
4. Pegar el mint y verificar que coincide carácter por carácter: `7yV9JzdVQoE5NA6A9fpU82kHoZhYJ5YV7ejuND6Kpump`
5. Configurar el slippage: 10% (liquidez $38.506, consulta 18/12/2026 09:08 UTC)
6. Verificar el contrato en Solscan (https://solscan.io/token/7yV9JzdVQoE5NA6A9fpU82kHoZhYJ5YV7ejuND6Kpump) y el par en DexScreener (https://dexscreener.com/solana/HEfCgvrxoHKZziu2kZL98oqQudbNBkFSHsUMyWMEW1xT); mint authority / freeze authority: revocada / revocada · holders 1.790 · top-10 26,38% (consulta 18/12/2026 09:08 UTC)
7. Ejecutar el swap
8. Confirmar la transacción en Solscan. Si el token no aparece en la wallet, agregarlo pegando el mint

### 1.3 Verificación previa

- Contrato en Solscan: https://solscan.io/token/7yV9JzdVQoE5NA6A9fpU82kHoZhYJ5YV7ejuND6Kpump
- Par en DexScreener: https://dexscreener.com/solana/HEfCgvrxoHKZziu2kZL98oqQudbNBkFSHsUMyWMEW1xT
- Página del lanzamiento (pump.fun): https://pump.fun/coin/7yV9JzdVQoE5NA6A9fpU82kHoZhYJ5YV7ejuND6Kpump
- Datos para comparar: mint authority / freeze authority: revocada / revocada · holders 1.790 · top-10 26,38% (consulta 18/12/2026 09:08 UTC)
- [P] enlaces de swap con el par precargado: pendientes de verificación manual de Dirección (doc 24 §1.5); hasta entonces, sitio oficial + mint para pegar

---

## 📊 2. Identificación del activo

| Campo | Valor | Fuente / momento |
|---|---|---|
| Nombre / symbol | 像素谷 / pixel | registro de la detección (trending) |
| Mint / contrato | `7yV9JzdVQoE5NA6A9fpU82kHoZhYJ5YV7ejuND6Kpump` | registro de la detección |
| Chain / DEX / par | Solana / pumpswap / `HEfCgvrxoHKZziu2kZL98oqQudbNBkFSHsUMyWMEW1xT` | DexScreener, al detectar (27 par(es) en la consulta 18/12/2026 09:08 UTC) |
| Deployer | `HsuzUYWH5h3gGn9wT3mpr1gfWNEd6pFbdnZAWArwWfJK` | RugCheck `creator` |
| Par creado | 17/12/2026 18:42 UTC | DexScreener `pairCreatedAt` |
| Edad del par al detectar / al alertar / ahora | 14,4 h / 14,4 h / 14,4 h | cálculo con `pairCreatedAt` |
| Mint / freeze authority | revocada / revocada | RugCheck y GoPlus, consulta 18/12/2026 09:08 UTC |
| Holders / top-10 | 1.790 / 26,38% | RugCheck `totalHolders` y suma de `topHolders[:10].pct`, consulta 18/12/2026 09:08 UTC |
| Holders efectivos del top-10 | 7,4 | (Σp)² / Σp² sobre el top-10 de RugCheck: 10 = los diez con el mismo peso; 1 = uno concentra todo |
| Liquidez bloqueada | pump_fun_amm 100% | RugCheck `markets[].lp.lpLockedPct`, consulta 18/12/2026 09:08 UTC |
| Etiquetas de RugCheck | ninguna | RugCheck `risks[].name` (texto de la fuente), consulta 18/12/2026 09:08 UTC |
| Links | DexScreener: https://dexscreener.com/solana/HEfCgvrxoHKZziu2kZL98oqQudbNBkFSHsUMyWMEW1xT · Solscan: https://solscan.io/token/7yV9JzdVQoE5NA6A9fpU82kHoZhYJ5YV7ejuND6Kpump · pump.fun: https://pump.fun/coin/7yV9JzdVQoE5NA6A9fpU82kHoZhYJ5YV7ejuND6Kpump · web: https://github.com/cayden970207/nb3-pixel-character-craft · twitter: https://x.com/Cayden970207/status/2132164349829738788?a=TxbmAVTNFGtrNshbOwc&s=20 | consulta 18/12/2026 09:08 UTC |

---

## 🧬 3. Naturaleza del activo

- **Tipo:** Memecoin (grupo a: memecoins micro-cap, doc 23) · origen: lanzada en pump.fun, migrada a pumpswap
- **Categoría / narrativa:** n/d (CoinGecko sin ficha para este contrato; sin narrativa en el registro curado)
- **Qué promete / qué representa:** sin descripción publicada (RugCheck `fileMeta.description` (metadata del token), consulta 18/12/2026 09:08 UTC)
- **Historia:**
  - Par creado el 17/12/2026 18:42 UTC (DexScreener `pairCreatedAt`).
  - Detectado el 18/12/2026 09:07 UTC, con el par a 14,4 h de creado: precio $0,0003452, mcap $345.237, liquidez $38.246.
  - Velas de 1 h de GeckoTerminal (16, desde 17/12/2026 18:00 UTC): apertura $0,00002288 · máximo $0,0004990 (18/12/2026 07:00 UTC) · mínimo $0,00001082 (17/12/2026 23:00 UTC) · último cierre $0,0003485.
  - En la consulta 18/12/2026 09:08 UTC: precio $0,0003497, liquidez $38.506, FDV $349.719.

---

## 🔬 4. Método científico aplicado

**Score:** suma de componentes de `script_82.score_token`, recortada a 0–100. Registrado con el scorer **7.2.1**; vigente: **7.2.1**. Tabla de componentes: Anexo C del doc 24.

**Datos de entrada** (DexScreener vía script_82, al detectar: 18/12/2026 09:07 UTC):

| Dato | Valor |
|---|---|
| Precio | $0,0003452 |
| Liquidez | $38.246 |
| MCap | $345.237 |
| Volumen 24 h | $801.396 |
| Cambio 24 h | +1.413% |
| Cambio m5 / h1 | -8,4% / -3,9% |
| Volumen m5 / h1 | $9.926 / $170.105 |
| Trades m5 (compras / ventas) | 152 / 130 |
| Edad del par | 14,4 h |
| Score del feed (WS) | 68 |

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

Desglose reconstruido desde los motivos registrados; suma 75 = score registrado 75 [V].

| Componente | Condición | Valor observado | Puntos |
|---|---|---|---|
| Score del feed | score WS × 0,3 | WS 68 × 0,3 | +20,6 |
| MCap | ≥ $100K | $345.237 | +15 |
| Volumen 24 h | ≥ $100K | $801.396 | +15 |
| Volumen m5 | > $1K (par maduro) | $9.926 | +10 |
| Liquidez | ≥ $20K | $38.246 | +5 |
| Cambio 24 h | ≥ +50% | +1.413% | +10 |
| Sobrecompra | cambio 24 h > 500% con liq/mcap ≥ 3% | +1.413% · liq/mcap 11,1% | +0 |
| **Total** | recortado a 0–100 |  | **75** |

**Recalculado con el scorer vigente 7.2.1** sobre los mismos datos (reloj fijado en 2026-12-18T09:07:57+00:00, sin estado previo): **75** · motivos: WS score alto, MCap > $100K, Volumen alto, Volumen activo m5 (>$1K), Liquidez mínima, Pump 24h, SOBRECOMPRA MEDIA (>500%) + liq/mcap=11.1% >=3% (sin penalización).

**Población** (scorer 7.2.1, 02_Analisis/shadow_v4/_accumulated.json): 134 de 48.342 tokens analizados (0,28%) quedan ≥ 56. Con score 75, este activo queda en el percentil 99,8 de esa población.
**Baseline de la primaria:** 10,5% (tasa de la población sin filtro, doc 22 §1.1).

---

## ⏱️ 6. Vigencia estimada

- **Ventana operativa:** < 48 h desde 18/12/2026 09:08 UTC, hasta 20/12/2026 09:08 UTC · vigente: quedan 48,0 h.
- **Aceleración al detectar:** cambio m5 -8,4% · h1 -3,9% · h24 +1.413% · volumen m5/h1 0,06 · edad del par 14,4 h.
- **Precio de entrada** (alerta): $0,0003452.
- **Consulta 18/12/2026 09:08 UTC:** $0,0003497 (+1,3% vs la entrada).
- **Métrica dual de este activo:** n/d (sin consulta de velas).
- **Duración histórica de eventos similares** (aciertos primarios del legado v7.1, n = 38 de 75 con velas, medianas): máximo +113% · mínimo posterior -99,6% · último precio a 48 h -99,5%.

---

## 📚 7. Fuentes verificables

- **Registro de la detección:** `02_Analisis/alerts/alert_7yV9JzdVQoE5NA6A9fpU82kHoZhYJ5YV7ejuND6Kpump_2026-12-18_090801.json` · blob `6b1442ffe560e3cd0ec2fb5b874b6013daa18660` · commit pendiente (archivo sin commitear)
- **Archivo de la corrida:** `01_Datos_Crudos/final_detection/detection_2026-12-18_090252.json` · blob `ca4a67fd71c0d72026e01a2a55aea460656c5840` · commit pendiente (archivo sin commitear)
- **Alerta:** `02_Analisis/alerts/_all_alerts.json`, timestamp `2026-12-18_090801`, status `active_tracking`.
- **Consultas:**
  - DexScreener (vía script_82): https://api.dexscreener.com/latest/dex/tokens/7yV9JzdVQoE5NA6A9fpU82kHoZhYJ5YV7ejuND6Kpump · registro · 18/12/2026 09:07 UTC
  - DexScreener: https://api.dexscreener.com/latest/dex/tokens/7yV9JzdVQoE5NA6A9fpU82kHoZhYJ5YV7ejuND6Kpump · HTTP 200 · 18/12/2026 09:08 UTC
  - RugCheck: https://api.rugcheck.xyz/v1/tokens/7yV9JzdVQoE5NA6A9fpU82kHoZhYJ5YV7ejuND6Kpump/report · HTTP 200 · 18/12/2026 09:08 UTC
  - GoPlus: https://api.gopluslabs.io/api/v1/solana/token_security?contract_addresses=7yV9JzdVQoE5NA6A9fpU82kHoZhYJ5YV7ejuND6Kpump · HTTP 200 · 18/12/2026 09:08 UTC
  - GeckoTerminal (velas 1 h): https://api.geckoterminal.com/api/v2/networks/solana/pools/HEfCgvrxoHKZziu2kZL98oqQudbNBkFSHsUMyWMEW1xT/ohlcv/hour?limit=1000 · HTTP 200 · 18/12/2026 09:08 UTC
  - CoinGecko (ficha por contrato): https://api.coingecko.com/api/v3/coins/solana/contract/7yV9JzdVQoE5NA6A9fpU82kHoZhYJ5YV7ejuND6Kpump · HTTP 404 · 18/12/2026 09:08 UTC
  - Binance (data-api): https://data-api.binance.vision/api/v3/exchangeInfo?symbol=PIXELUSDT · HTTP 200 · 18/12/2026 09:08 UTC
  - Coinbase (API pública): https://api.exchange.coinbase.com/products/PIXEL-USD · HTTP 404 · 18/12/2026 09:08 UTC
- **Consistencia entre fuentes** (diferencia relativa):
  - Liquidez DexScreener vs RugCheck: $38.506 vs $30.090 → 21,85%
  - Precio DexScreener vs último cierre 1 h de GeckoTerminal: $0,0003497 vs $0,0003485 → 0,35%
- **Auditar el score** (desde la raíz del repo; reloj fijado en el momento de la detección):

  ```bash
  python -c "import json,importlib.util as u;from unittest import mock;s=u.spec_from_file_location('s82','04_Config/scripts/script_82_final_detection.py');m=u.module_from_spec(s);s.loader.exec_module(m);d=json.load(open('02_Analisis/alerts/alert_7yV9JzdVQoE5NA6A9fpU82kHoZhYJ5YV7ejuND6Kpump_2026-12-18_090801.json',encoding='utf-8'));d=d.get('7yV9JzdVQoE5NA6A9fpU82kHoZhYJ5YV7ejuND6Kpump',d);p=mock.patch('time.time',return_value=1797584877);p.start();print(m.SCORING_VERSION,m.score_token(d['token'],d.get('dexscreener')))"
  ```

- **Regenerar este dossier:** `python 04_Config/scripts/script_113_dossier_builder.py --mint 7yV9JzdVQoE5NA6A9fpU82kHoZhYJ5YV7ejuND6Kpump --chain solana --stdout`
- **Métrica dual de todas las alertas en sombra:** `python 04_Config/scripts/monitor_shadow.py`
- **Dossier:** versión 1.0 · armado 18/12/2026 09:08 UTC · modo live · huella de los datos de entrada (SHA-256 de `inputs` del .json): `8b8252493c5a8e27…`
