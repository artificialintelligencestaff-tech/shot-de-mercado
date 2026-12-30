# The Claude Terminator (Claudinator) — dossier

🎴 Memecoin en Solana (lanzada en pump.fun, migrada a pumpswap) · precio $0,0004565 · liquidez $67.263 · mcap $454.799 (al detectar)  
Detectado el 30/12/2026 08:39 UTC por: WS score alto, MCap > $100K, Volumen masivo (score 100, scorer 7.2.1)  
Cómo adquirirlo: Phantom → Jupiter · slippage 5%  
Ventana de la señal: hasta el 01/01/2027 08:40 UTC (< 48 h) · vigente: quedan 48,0 h  
Material educativo y documentación del método. No es asesoría financiera.  

---

## 🛒 1. Cómo adquirir Claudinator

Estudio de cómo se adquiere Claudinator, con los datos de su par.

**Ruta en Solana:** Phantom (https://phantom.app) o Solflare (https://solflare.com) → fondear con SOL o USDC → Jupiter (https://jup.ag) · alternativas: Raydium (https://raydium.io), Orca (https://www.orca.so)

La liquidez principal está en **pumpswap**; un agregador como Jupiter enruta la orden hacia ese pool.

Ruta por exchange centralizado: no cotiza en Binance ni en Coinbase (consulta 30/12/2026 08:40 UTC; CoinGecko sin ficha para este contrato).

### 1.1 Estudio de liquidez del par

| Momento | Pool principal | Liquidez (L) | Slippage sugerido | Impacto $100 | Impacto $1.000 | Impacto $10.000 | Orden con prima 1% | Orden con prima 3% |
|---|---|---|---|---|---|---|---|---|
| al detectar · 30/12/2026 08:39 UTC | pumpswap `8HENqQo…Giym` | $67.263 | 5% | 0,297% | 2,973% | 29,734% | $336 | $1.009 |
| consulta 30/12/2026 08:40 UTC | pumpswap `8HENqQo…Giym` | $67.263 | 5% | 0,297% | 2,973% | 29,734% | $336 | $1.009 |

Modelo: pool de producto constante sin comisiones, con la mitad de L del lado cotizado. La prima del precio promedio de ejecución sobre el spot es **2Δ/L**; el tamaño con prima x es **Δ = x·L/2**. Un agregador puede repartir la orden entre pools. Sin L conocida (bonding curve), el monto exacto lo muestra el DEX. Slippage por tramo de L [H, doc 24 §1.2].

### 1.2 Pasos

1. Instalar la wallet: Phantom (https://phantom.app) o Solflare (https://solflare.com)
2. Fondearla con SOL o USDC, comprados en Binance, Coinbase o Kraken y enviados a la dirección de la wallet. Dejar un resto de SOL para las comisiones de red
3. Conectar la wallet a Jupiter (https://jup.ag); la liquidez principal está en pumpswap
4. Pegar el mint y verificar que coincide carácter por carácter: `GGUBQzLJSHoKnWj8bTQFTG5cHKS8EM5DD8GjB1rzpump`
5. Configurar el slippage: 5% (liquidez $67.263, consulta 30/12/2026 08:40 UTC)
6. Verificar el contrato en Solscan (https://solscan.io/token/GGUBQzLJSHoKnWj8bTQFTG5cHKS8EM5DD8GjB1rzpump) y el par en DexScreener (https://dexscreener.com/solana/8HENqQoaGxJ3G9wgX1dgPB5X6YxpdYFzjK3nfZq2Giym); mint authority / freeze authority: revocada / revocada · holders 6.932 · top-10 26,07% (consulta 30/12/2026 08:40 UTC)
7. Ejecutar el swap
8. Confirmar la transacción en Solscan. Si el token no aparece en la wallet, agregarlo pegando el mint

### 1.3 Verificación previa

- Contrato en Solscan: https://solscan.io/token/GGUBQzLJSHoKnWj8bTQFTG5cHKS8EM5DD8GjB1rzpump
- Par en DexScreener: https://dexscreener.com/solana/8HENqQoaGxJ3G9wgX1dgPB5X6YxpdYFzjK3nfZq2Giym
- Página del lanzamiento (pump.fun): https://pump.fun/coin/GGUBQzLJSHoKnWj8bTQFTG5cHKS8EM5DD8GjB1rzpump
- Datos para comparar: mint authority / freeze authority: revocada / revocada · holders 6.932 · top-10 26,07% (consulta 30/12/2026 08:40 UTC)
- [P] enlaces de swap con el par precargado: pendientes de verificación manual de Dirección (doc 24 §1.5); hasta entonces, sitio oficial + mint para pegar

---

## 📊 2. Identificación del activo

| Campo | Valor | Fuente / momento |
|---|---|---|
| Nombre / symbol | The Claude Terminator / Claudinator | registro de la detección (trending) |
| Mint / contrato | `GGUBQzLJSHoKnWj8bTQFTG5cHKS8EM5DD8GjB1rzpump` | registro de la detección |
| Chain / DEX / par | Solana / pumpswap / `8HENqQoaGxJ3G9wgX1dgPB5X6YxpdYFzjK3nfZq2Giym` | DexScreener, al detectar (30 par(es) en la consulta 30/12/2026 08:40 UTC) |
| Deployer | `Ht62StajmJBsiAdDzkAZKw5fsbWTkToqSgy2sHJCmREt` | RugCheck `creator` |
| Par creado | 29/12/2026 23:25 UTC | DexScreener `pairCreatedAt` |
| Edad del par al detectar / al alertar / ahora | 9,2 h / 9,2 h / 9,3 h | cálculo con `pairCreatedAt` |
| Mint / freeze authority | revocada / revocada | RugCheck y GoPlus, consulta 30/12/2026 08:40 UTC |
| Holders / top-10 | 6.932 / 26,07% | RugCheck `totalHolders` y suma de `topHolders[:10].pct`, consulta 30/12/2026 08:40 UTC |
| Holders efectivos del top-10 | 7,1 | (Σp)² / Σp² sobre el top-10 de RugCheck: 10 = los diez con el mismo peso; 1 = uno concentra todo |
| Liquidez bloqueada | pump_fun_amm 69% | RugCheck `markets[].lp.lpLockedPct`, consulta 30/12/2026 08:40 UTC |
| Etiquetas de RugCheck | ninguna | RugCheck `risks[].name` (texto de la fuente), consulta 30/12/2026 08:40 UTC |
| Links | DexScreener: https://dexscreener.com/solana/8HENqQoaGxJ3G9wgX1dgPB5X6YxpdYFzjK3nfZq2Giym · Solscan: https://solscan.io/token/GGUBQzLJSHoKnWj8bTQFTG5cHKS8EM5DD8GjB1rzpump · pump.fun: https://pump.fun/coin/GGUBQzLJSHoKnWj8bTQFTG5cHKS8EM5DD8GjB1rzpump · web: https://claudinator.world · twitter: https://x.com/ClaudinatorMeme | consulta 30/12/2026 08:40 UTC |

---

## 🧬 3. Naturaleza del activo

- **Tipo:** Memecoin (grupo a: memecoins micro-cap, doc 23) · origen: lanzada en pump.fun, migrada a pumpswap
- **Categoría / narrativa:** n/d (CoinGecko sin ficha para este contrato; sin narrativa en el registro curado)
- **Qué promete / qué representa:** sin descripción publicada (RugCheck `fileMeta.description` (metadata del token), consulta 30/12/2026 08:40 UTC)
- **Historia:**
  - Par creado el 29/12/2026 23:25 UTC (DexScreener `pairCreatedAt`).
  - Detectado el 30/12/2026 08:39 UTC, con el par a 9,2 h de creado: precio $0,0004565, mcap $454.799, liquidez $67.263.
  - Velas de 1 h de GeckoTerminal (10, desde 29/12/2026 23:00 UTC): apertura $0,00003873 · máximo $0,001340 (30/12/2026 00:00 UTC) · mínimo $0,00003873 (29/12/2026 23:00 UTC) · último cierre $0,0004556.
  - En la consulta 30/12/2026 08:40 UTC: precio $0,0004565, liquidez $67.263, FDV $454.799.

---

## 🔬 4. Método científico aplicado

**Score:** suma de componentes de `script_82.score_token`, recortada a 0–100. Registrado con el scorer **7.2.1**; vigente: **7.2.1**. Tabla de componentes: Anexo C del doc 24.

**Datos de entrada** (DexScreener vía script_82, al detectar: 30/12/2026 08:39 UTC):

| Dato | Valor |
|---|---|
| Precio | $0,0004565 |
| Liquidez | $67.263 |
| MCap | $454.799 |
| Volumen 24 h | $1.856.365 |
| Cambio 24 h | +1.070% |
| Cambio m5 / h1 | +0,5% / +7,4% |
| Volumen m5 / h1 | $3.464 / $50.519 |
| Trades m5 (compras / ventas) | 414 / 341 |
| Edad del par | 9,2 h |
| Score del feed (WS) | 66 |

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
| Score del feed | score WS × 0,3 | WS 66 × 0,3 | +19,9 |
| MCap | ≥ $100K | $454.799 | +15 |
| Volumen 24 h | ≥ $1M | $1.856.365 | +20 |
| Momentum | m5 > 0 y h1 > 0 (par maduro) | m5 +0,5% · h1 +7,4% | +20 |
| Volumen m5 | > $1K (par maduro) | $3.464 | +10 |
| Liquidez | ≥ $50K | $67.263 | +10 |
| Cambio 24 h | ≥ +50% | +1.070% | +10 |
| Sobrecompra | cambio 24 h > 500% con liq/mcap ≥ 3% | +1.070% · liq/mcap 14,8% | +0 |
| **Total** | recortado a 0–100 |  | **100** |

**Recalculado con el scorer vigente 7.2.1** sobre los mismos datos (reloj fijado en 2026-12-30T08:39:55+00:00, sin estado previo): **100** · motivos: WS score alto, MCap > $100K, Volumen masivo, Momentum corto+medio positivo, Volumen activo m5 (>$1K), Liquidez decente, Pump 24h, SOBRECOMPRA MEDIA (>500%) + liq/mcap=14.8% >=3% (sin penalización).

**Población** (scorer 7.2.1, 02_Analisis/shadow_v4/_accumulated.json): 151 de 49.365 tokens analizados (0,31%) quedan ≥ 56. Con score 100, este activo queda en el percentil 99,9 de esa población.
**Baseline de la primaria:** 10,5% (tasa de la población sin filtro, doc 22 §1.1).

---

## ⏱️ 6. Vigencia estimada

- **Ventana operativa:** < 48 h desde 30/12/2026 08:40 UTC, hasta 01/01/2027 08:40 UTC · vigente: quedan 48,0 h.
- **Aceleración al detectar:** cambio m5 +0,5% · h1 +7,4% · h24 +1.070% · volumen m5/h1 0,07 · edad del par 9,2 h.
- **Precio de entrada** (alerta): $0,0004565.
- **Consulta 30/12/2026 08:40 UTC:** $0,0004565 (+0,0% vs la entrada).
- **Métrica dual de este activo:** n/d (sin consulta de velas).
- **Duración histórica de eventos similares** (aciertos primarios del legado v7.1, n = 38 de 75 con velas, medianas): máximo +113% · mínimo posterior -99,6% · último precio a 48 h -99,5%.

---

## 📚 7. Fuentes verificables

- **Registro de la detección:** `02_Analisis/alerts/alert_GGUBQzLJSHoKnWj8bTQFTG5cHKS8EM5DD8GjB1rzpump_2026-12-30_084005.json` · blob `9b116a7a30e46d8e1134c69618ffdd884de12bff` · commit pendiente (archivo sin commitear)
- **Archivo de la corrida:** `01_Datos_Crudos/final_detection/detection_2026-12-30_083453.json` · blob `6afe3a6677c7d56001e3c86857cbd2563fa5be19` · commit pendiente (archivo sin commitear)
- **Alerta:** `02_Analisis/alerts/_all_alerts.json`, timestamp `2026-12-30_084005`, status `active_tracking`.
- **Consultas:**
  - DexScreener (vía script_82): https://api.dexscreener.com/latest/dex/tokens/GGUBQzLJSHoKnWj8bTQFTG5cHKS8EM5DD8GjB1rzpump · registro · 30/12/2026 08:39 UTC
  - DexScreener: https://api.dexscreener.com/latest/dex/tokens/GGUBQzLJSHoKnWj8bTQFTG5cHKS8EM5DD8GjB1rzpump · HTTP 200 · 30/12/2026 08:40 UTC
  - RugCheck: https://api.rugcheck.xyz/v1/tokens/GGUBQzLJSHoKnWj8bTQFTG5cHKS8EM5DD8GjB1rzpump/report · HTTP 200 · 30/12/2026 08:40 UTC
  - GoPlus: https://api.gopluslabs.io/api/v1/solana/token_security?contract_addresses=GGUBQzLJSHoKnWj8bTQFTG5cHKS8EM5DD8GjB1rzpump · HTTP 200 · 30/12/2026 08:40 UTC
  - GeckoTerminal (velas 1 h): https://api.geckoterminal.com/api/v2/networks/solana/pools/8HENqQoaGxJ3G9wgX1dgPB5X6YxpdYFzjK3nfZq2Giym/ohlcv/hour?limit=1000 · HTTP 200 · 30/12/2026 08:40 UTC
  - CoinGecko (ficha por contrato): https://api.coingecko.com/api/v3/coins/solana/contract/GGUBQzLJSHoKnWj8bTQFTG5cHKS8EM5DD8GjB1rzpump · HTTP 404 · 30/12/2026 08:40 UTC
  - Binance (data-api): https://data-api.binance.vision/api/v3/exchangeInfo?symbol=CLAUDINATORUSDT · HTTP 400 · 30/12/2026 08:40 UTC
  - Coinbase (API pública): https://api.exchange.coinbase.com/products/CLAUDINATOR-USD · HTTP 404 · 30/12/2026 08:40 UTC
- **Consistencia entre fuentes** (diferencia relativa):
  - Liquidez DexScreener vs RugCheck: $67.263 vs $67.095 → 0,25%
  - Precio DexScreener vs último cierre 1 h de GeckoTerminal: $0,0004565 vs $0,0004556 → 0,19%
- **Auditar el score** (desde la raíz del repo; reloj fijado en el momento de la detección):

  ```bash
  python -c "import json,importlib.util as u;from unittest import mock;s=u.spec_from_file_location('s82','04_Config/scripts/script_82_final_detection.py');m=u.module_from_spec(s);s.loader.exec_module(m);d=json.load(open('02_Analisis/alerts/alert_GGUBQzLJSHoKnWj8bTQFTG5cHKS8EM5DD8GjB1rzpump_2026-12-30_084005.json',encoding='utf-8'));d=d.get('GGUBQzLJSHoKnWj8bTQFTG5cHKS8EM5DD8GjB1rzpump',d);p=mock.patch('time.time',return_value=1798619995);p.start();print(m.SCORING_VERSION,m.score_token(d['token'],d.get('dexscreener')))"
  ```

- **Regenerar este dossier:** `python 04_Config/scripts/script_113_dossier_builder.py --mint GGUBQzLJSHoKnWj8bTQFTG5cHKS8EM5DD8GjB1rzpump --chain solana --stdout`
- **Métrica dual de todas las alertas en sombra:** `python 04_Config/scripts/monitor_shadow.py`
- **Dossier:** versión 1.0 · armado 30/12/2026 08:40 UTC · modo live · huella de los datos de entrada (SHA-256 de `inputs` del .json): `d29d142e52f9c21c…`
