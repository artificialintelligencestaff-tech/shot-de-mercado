# DeadManRolln (DMR) — dossier

🎴 Memecoin en Solana (lanzada en pump.fun, migrada a pumpswap) · precio $0,001010 · liquidez $75.852 · mcap $1.010.705 (al detectar)  
Detectado el 16/12/2026 04:01 UTC por: WS score alto, MCap > $1M, Volumen masivo (score 98, scorer 7.2.1)  
Cómo adquirirlo: Phantom → Jupiter · slippage 5%  
Ventana de la señal: hasta el 18/12/2026 04:01 UTC (< 48 h) · vigente: quedan 48,0 h  
Material educativo y documentación del método. No es asesoría financiera.  

---

## 🛒 1. Cómo adquirir DMR

Estudio de cómo se adquiere DMR, con los datos de su par.

**Ruta en Solana:** Phantom (https://phantom.app) o Solflare (https://solflare.com) → fondear con SOL o USDC → Jupiter (https://jup.ag) · alternativas: Raydium (https://raydium.io), Orca (https://www.orca.so)

La liquidez principal está en **pumpswap**; un agregador como Jupiter enruta la orden hacia ese pool.

Ruta por exchange centralizado: no cotiza en Binance ni en Coinbase (consulta 16/12/2026 04:02 UTC; CoinGecko sin ficha para este contrato).

### 1.1 Estudio de liquidez del par

| Momento | Pool principal | Liquidez (L) | Slippage sugerido | Impacto $100 | Impacto $1.000 | Impacto $10.000 | Orden con prima 1% | Orden con prima 3% |
|---|---|---|---|---|---|---|---|---|
| al detectar · 16/12/2026 04:01 UTC | pumpswap `84ur2Zf…fsh7` | $75.852 | 5% | 0,264% | 2,637% | 26,367% | $379 | $1.138 |
| consulta 16/12/2026 04:02 UTC | pumpswap `84ur2Zf…fsh7` | $75.277 | 5% | 0,266% | 2,657% | 26,569% | $376 | $1.129 |

Modelo: pool de producto constante sin comisiones, con la mitad de L del lado cotizado. La prima del precio promedio de ejecución sobre el spot es **2Δ/L**; el tamaño con prima x es **Δ = x·L/2**. Un agregador puede repartir la orden entre pools. Sin L conocida (bonding curve), el monto exacto lo muestra el DEX. Slippage por tramo de L [H, doc 24 §1.2].

### 1.2 Pasos

1. Instalar la wallet: Phantom (https://phantom.app) o Solflare (https://solflare.com)
2. Fondearla con SOL o USDC, comprados en Binance, Coinbase o Kraken y enviados a la dirección de la wallet. Dejar un resto de SOL para las comisiones de red
3. Conectar la wallet a Jupiter (https://jup.ag); la liquidez principal está en pumpswap
4. Pegar el mint y verificar que coincide carácter por carácter: `63hc4n3M1wjJCie9Ri1t78971Ky51uH3MBkr1dYBpump`
5. Configurar el slippage: 5% (liquidez $75.277, consulta 16/12/2026 04:02 UTC)
6. Verificar el contrato en Solscan (https://solscan.io/token/63hc4n3M1wjJCie9Ri1t78971Ky51uH3MBkr1dYBpump) y el par en DexScreener (https://dexscreener.com/solana/84ur2ZfNvubS6cw8WzRGFfiUQLioYw7c81NuR7ctfsh7); mint authority / freeze authority: revocada / revocada · holders 15.064 · top-10 19,04% (consulta 16/12/2026 04:02 UTC)
7. Ejecutar el swap
8. Confirmar la transacción en Solscan. Si el token no aparece en la wallet, agregarlo pegando el mint

### 1.3 Verificación previa

- Contrato en Solscan: https://solscan.io/token/63hc4n3M1wjJCie9Ri1t78971Ky51uH3MBkr1dYBpump
- Par en DexScreener: https://dexscreener.com/solana/84ur2ZfNvubS6cw8WzRGFfiUQLioYw7c81NuR7ctfsh7
- Página del lanzamiento (pump.fun): https://pump.fun/coin/63hc4n3M1wjJCie9Ri1t78971Ky51uH3MBkr1dYBpump
- Datos para comparar: mint authority / freeze authority: revocada / revocada · holders 15.064 · top-10 19,04% (consulta 16/12/2026 04:02 UTC)
- [P] enlaces de swap con el par precargado: pendientes de verificación manual de Dirección (doc 24 §1.5); hasta entonces, sitio oficial + mint para pegar

---

## 📊 2. Identificación del activo

| Campo | Valor | Fuente / momento |
|---|---|---|
| Nombre / symbol | DeadManRolln / DMR | registro de la detección (trending) |
| Mint / contrato | `63hc4n3M1wjJCie9Ri1t78971Ky51uH3MBkr1dYBpump` | registro de la detección |
| Chain / DEX / par | Solana / pumpswap / `84ur2ZfNvubS6cw8WzRGFfiUQLioYw7c81NuR7ctfsh7` | DexScreener, al detectar (30 par(es) en la consulta 16/12/2026 04:02 UTC) |
| Deployer | `JJL82B7LtMWAPtGgpxYfmAtFwVKyoFfeTsGRkwDG6Yf` | RugCheck `creator` |
| Par creado | 15/12/2026 19:06 UTC | DexScreener `pairCreatedAt` |
| Edad del par al detectar / al alertar / ahora | 8,9 h / 8,9 h / 8,9 h | cálculo con `pairCreatedAt` |
| Mint / freeze authority | revocada / revocada | RugCheck y GoPlus, consulta 16/12/2026 04:02 UTC |
| Holders / top-10 | 15.064 / 19,04% | RugCheck `totalHolders` y suma de `topHolders[:10].pct`, consulta 16/12/2026 04:02 UTC |
| Holders efectivos del top-10 | 8,6 | (Σp)² / Σp² sobre el top-10 de RugCheck: 10 = los diez con el mismo peso; 1 = uno concentra todo |
| Liquidez bloqueada | pump_fun_amm 100%; meteoraDlmm 0%; meteoraDlmm 0%; meteoraDlmm 0%; orca 0%; meteoraDlmm 0%; meteora_damm_v2 0%; meteoraDlmm 0%; orca 0%; orca 0%; orca 0%; orca 0%; orca 0%; meteora_damm_v2 0%; orca 0%; meteora_damm_v2 0%; meteora_damm_v2 0% | RugCheck `markets[].lp.lpLockedPct`, consulta 16/12/2026 04:02 UTC |
| Etiquetas de RugCheck | ninguna | RugCheck `risks[].name` (texto de la fuente), consulta 16/12/2026 04:02 UTC |
| Links | DexScreener: https://dexscreener.com/solana/84ur2ZfNvubS6cw8WzRGFfiUQLioYw7c81NuR7ctfsh7 · Solscan: https://solscan.io/token/63hc4n3M1wjJCie9Ri1t78971Ky51uH3MBkr1dYBpump · pump.fun: https://pump.fun/coin/63hc4n3M1wjJCie9Ri1t78971Ky51uH3MBkr1dYBpump · web: https://pump.fun/coin/63hc4n3M1wjJCie9Ri1t78971Ky51uH3MBkr1dYBpump?clip=20261215_205856%3A2663020_20261215_205825&autoclip=1 · twitter: https://x.com/DeadManRolln/status/2132914593085456518?a=7hoA26_T5hZ8UHXgcfc&s=20 | consulta 16/12/2026 04:02 UTC |

---

## 🧬 3. Naturaleza del activo

- **Tipo:** Memecoin (grupo a: memecoins micro-cap, doc 23) · origen: lanzada en pump.fun, migrada a pumpswap
- **Categoría / narrativa:** scanner multi-chain: grupo a (memecoins micro-cap, trending_pools de solana)
- **Qué promete / qué representa:** sin descripción publicada (RugCheck `fileMeta.description` (metadata del token), consulta 16/12/2026 04:02 UTC)
- **Historia:**
  - Par creado el 15/12/2026 19:06 UTC (DexScreener `pairCreatedAt`).
  - Detectado el 16/12/2026 04:01 UTC, con el par a 8,9 h de creado: precio $0,001010, mcap $1.010.705, liquidez $75.852.
  - Velas de 1 h de GeckoTerminal (10, desde 15/12/2026 19:00 UTC): apertura $0,00002313 · máximo $0,002140 (15/12/2026 22:00 UTC) · mínimo $0,00001619 (15/12/2026 19:00 UTC) · último cierre $0,001002.
  - En la consulta 16/12/2026 04:02 UTC: precio $0,0009955, liquidez $75.277, FDV $995.565.

---

## 🔬 4. Método científico aplicado

**Score:** suma de componentes de `script_82.score_token`, recortada a 0–100. Registrado con el scorer **7.2.1**; vigente: **7.2.1**. Tabla de componentes: Anexo C del doc 24.

**Datos de entrada** (DexScreener vía script_82, al detectar: 16/12/2026 04:01 UTC):

| Dato | Valor |
|---|---|
| Precio | $0,001010 |
| Liquidez | $75.852 |
| MCap | $1.010.705 |
| Volumen 24 h | $4.891.514 |
| Cambio 24 h | +4.243% |
| Cambio m5 / h1 | -6,6% / -17,0% |
| Volumen m5 / h1 | $10.691 / $115.849 |
| Trades m5 (compras / ventas) | 80 / 69 |
| Edad del par | 8,9 h |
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

Desglose reconstruido desde los motivos registrados; suma 98 = score registrado 98 [V].

| Componente | Condición | Valor observado | Puntos |
|---|---|---|---|
| Score del feed | score WS × 0,3 | WS 78 × 0,3 | +23,4 |
| MCap | ≥ $1M | $1.010.705 | +25 |
| Volumen 24 h | ≥ $1M | $4.891.514 | +20 |
| Volumen m5 | > $1K (par maduro) | $10.691 | +10 |
| Liquidez | ≥ $50K | $75.852 | +10 |
| Cambio 24 h | ≥ +50% | +4.243% | +10 |
| Sobrecompra | cambio 24 h > 500% con liq/mcap ≥ 3% | +4.243% · liq/mcap 7,5% | +0 |
| **Total** | recortado a 0–100 |  | **98** |

**Recalculado con el scorer vigente 7.2.1** sobre los mismos datos (reloj fijado en 2026-12-16T04:01:30+00:00, sin estado previo): **98** · motivos: WS score alto, MCap > $1M, Volumen masivo, Volumen activo m5 (>$1K), Liquidez decente, Pump 24h, SOBRECOMPRA MEDIA (>500%) + liq/mcap=7.5% >=3% (sin penalización).

**Población** (scorer 7.2.1, 02_Analisis/shadow_v4/_accumulated.json): 127 de 48.213 tokens analizados (0,26%) quedan ≥ 56. Con score 98, este activo queda en el percentil 99,9 de esa población.
**Baseline de la primaria:** 10,5% (tasa de la población sin filtro, doc 22 §1.1).

---

## ⏱️ 6. Vigencia estimada

- **Ventana operativa:** < 48 h desde 16/12/2026 04:01 UTC, hasta 18/12/2026 04:01 UTC · vigente: quedan 48,0 h.
- **Aceleración al detectar:** cambio m5 -6,6% · h1 -17,0% · h24 +4.243% · volumen m5/h1 0,09 · edad del par 8,9 h.
- **Precio de entrada** (alerta): $0,001010.
- **Consulta 16/12/2026 04:02 UTC:** $0,0009955 (-1,4% vs la entrada).
- **Métrica dual de este activo:** n/d (sin consulta de velas).
- **Duración histórica de eventos similares** (aciertos primarios del legado v7.1, n = 38 de 75 con velas, medianas): máximo +113% · mínimo posterior -99,6% · último precio a 48 h -99,5%.

---

## 📚 7. Fuentes verificables

- **Registro de la detección:** `02_Analisis/alerts/alert_63hc4n3M1wjJCie9Ri1t78971Ky51uH3MBkr1dYBpump_2026-12-16_040147.json` · blob `75a77860321e891bbbec4fab1c3de3291f622b4f` · commit pendiente (archivo sin commitear)
- **Archivo de la corrida:** `01_Datos_Crudos/final_detection/detection_2026-12-16_035624.json` · blob `b7f9c34085e3fde20f63645aebbe830b080092fb` · commit pendiente (archivo sin commitear)
- **Alerta:** `02_Analisis/alerts/_all_alerts.json`, timestamp `2026-12-16_040147`, status `active_tracking`.
- **Consultas:**
  - DexScreener (vía script_82): https://api.dexscreener.com/latest/dex/tokens/63hc4n3M1wjJCie9Ri1t78971Ky51uH3MBkr1dYBpump · registro · 16/12/2026 04:01 UTC
  - DexScreener: https://api.dexscreener.com/latest/dex/tokens/63hc4n3M1wjJCie9Ri1t78971Ky51uH3MBkr1dYBpump · HTTP 200 · 16/12/2026 04:02 UTC
  - RugCheck: https://api.rugcheck.xyz/v1/tokens/63hc4n3M1wjJCie9Ri1t78971Ky51uH3MBkr1dYBpump/report · HTTP 200 · 16/12/2026 04:02 UTC
  - GoPlus: https://api.gopluslabs.io/api/v1/solana/token_security?contract_addresses=63hc4n3M1wjJCie9Ri1t78971Ky51uH3MBkr1dYBpump · HTTP 200 · 16/12/2026 04:02 UTC
  - GeckoTerminal (velas 1 h): https://api.geckoterminal.com/api/v2/networks/solana/pools/84ur2ZfNvubS6cw8WzRGFfiUQLioYw7c81NuR7ctfsh7/ohlcv/hour?limit=1000 · HTTP 200 · 16/12/2026 04:02 UTC
  - CoinGecko (ficha por contrato): https://api.coingecko.com/api/v3/coins/solana/contract/63hc4n3M1wjJCie9Ri1t78971Ky51uH3MBkr1dYBpump · HTTP 404 · 16/12/2026 04:02 UTC
  - Binance (data-api): https://data-api.binance.vision/api/v3/exchangeInfo?symbol=DMRUSDT · HTTP 400 · 16/12/2026 04:02 UTC
  - Coinbase (API pública): https://api.exchange.coinbase.com/products/DMR-USD · HTTP 404 · 16/12/2026 04:02 UTC
- **Consistencia entre fuentes** (diferencia relativa):
  - Liquidez DexScreener vs RugCheck: $75.277 vs $149.229 → 49,56%
  - Precio DexScreener vs último cierre 1 h de GeckoTerminal: $0,0009955 vs $0,001002 → 0,68%
- **Auditar el score** (desde la raíz del repo; reloj fijado en el momento de la detección):

  ```bash
  python -c "import json,importlib.util as u;from unittest import mock;s=u.spec_from_file_location('s82','04_Config/scripts/script_82_final_detection.py');m=u.module_from_spec(s);s.loader.exec_module(m);d=json.load(open('02_Analisis/alerts/alert_63hc4n3M1wjJCie9Ri1t78971Ky51uH3MBkr1dYBpump_2026-12-16_040147.json',encoding='utf-8'));d=d.get('63hc4n3M1wjJCie9Ri1t78971Ky51uH3MBkr1dYBpump',d);p=mock.patch('time.time',return_value=1797393690);p.start();print(m.SCORING_VERSION,m.score_token(d['token'],d.get('dexscreener')))"
  ```

- **Regenerar este dossier:** `python 04_Config/scripts/script_113_dossier_builder.py --mint 63hc4n3M1wjJCie9Ri1t78971Ky51uH3MBkr1dYBpump --chain solana --stdout`
- **Métrica dual de todas las alertas en sombra:** `python 04_Config/scripts/monitor_shadow.py`
- **Dossier:** versión 1.0 · armado 16/12/2026 04:02 UTC · modo live · huella de los datos de entrada (SHA-256 de `inputs` del .json): `3eac290975d754e6…`
