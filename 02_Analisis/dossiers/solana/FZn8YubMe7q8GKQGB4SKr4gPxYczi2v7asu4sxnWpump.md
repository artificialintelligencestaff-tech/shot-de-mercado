# New York Slut Exchange (NYSE) — dossier

🎴 Memecoin en Solana (lanzada en pump.fun, migrada a pumpswap) · precio $0,0001040 · liquidez $21.462 · mcap $104.096 (al detectar)  
Detectado el 06/12/2026 23:43 UTC por: WS score alto, MCap > $100K, Volumen alto (score 98, scorer 7.2.1)  
Cómo adquirirlo: Phantom → Jupiter · slippage 10%  
Ventana de la señal: hasta el 08/12/2026 23:44 UTC (< 48 h) · vigente: quedan 48,0 h  
Material educativo y documentación del método. No es asesoría financiera.  

---

## 🛒 1. Cómo adquirir NYSE

Estudio de cómo se adquiere NYSE, con los datos de su par.

**Ruta en Solana:** Phantom (https://phantom.app) o Solflare (https://solflare.com) → fondear con SOL o USDC → Jupiter (https://jup.ag) · alternativas: Raydium (https://raydium.io), Orca (https://www.orca.so)

La liquidez principal está en **pumpswap**; un agregador como Jupiter enruta la orden hacia ese pool.

Ruta por exchange centralizado: no cotiza en Binance ni en Coinbase (consulta 06/12/2026 23:44 UTC; CoinGecko sin ficha para este contrato).

### 1.1 Estudio de liquidez del par

| Momento | Pool principal | Liquidez (L) | Slippage sugerido | Impacto $100 | Impacto $1.000 | Impacto $10.000 | Orden con prima 1% | Orden con prima 3% |
|---|---|---|---|---|---|---|---|---|
| al detectar · 06/12/2026 23:43 UTC | pumpswap `9KU1S9U…usUF` | $21.462 | 10% | 0,932% | 9,319% | 93,190% | $107 | $322 |
| consulta 06/12/2026 23:44 UTC | pumpswap `9KU1S9U…usUF` | $20.785 | 10% | 0,962% | 9,622% | 96,221% | $104 | $312 |

Modelo: pool de producto constante sin comisiones, con la mitad de L del lado cotizado. La prima del precio promedio de ejecución sobre el spot es **2Δ/L**; el tamaño con prima x es **Δ = x·L/2**. Un agregador puede repartir la orden entre pools. Sin L conocida (bonding curve), el monto exacto lo muestra el DEX. Slippage por tramo de L [H, doc 24 §1.2].

### 1.2 Pasos

1. Instalar la wallet: Phantom (https://phantom.app) o Solflare (https://solflare.com)
2. Fondearla con SOL o USDC, comprados en Binance, Coinbase o Kraken y enviados a la dirección de la wallet. Dejar un resto de SOL para las comisiones de red
3. Conectar la wallet a Jupiter (https://jup.ag); la liquidez principal está en pumpswap
4. Pegar el mint y verificar que coincide carácter por carácter: `FZn8YubMe7q8GKQGB4SKr4gPxYczi2v7asu4sxnWpump`
5. Configurar el slippage: 10% (liquidez $20.785, consulta 06/12/2026 23:44 UTC)
6. Verificar el contrato en Solscan (https://solscan.io/token/FZn8YubMe7q8GKQGB4SKr4gPxYczi2v7asu4sxnWpump) y el par en DexScreener (https://dexscreener.com/solana/9KU1S9UT4VAy5jRGaA1NAbfjJzfudQvCekkKJoGYusUF); mint authority / freeze authority: revocada / revocada · holders 5.315 · top-10 13,08% (consulta 06/12/2026 23:44 UTC)
7. Ejecutar el swap
8. Confirmar la transacción en Solscan. Si el token no aparece en la wallet, agregarlo pegando el mint

### 1.3 Verificación previa

- Contrato en Solscan: https://solscan.io/token/FZn8YubMe7q8GKQGB4SKr4gPxYczi2v7asu4sxnWpump
- Par en DexScreener: https://dexscreener.com/solana/9KU1S9UT4VAy5jRGaA1NAbfjJzfudQvCekkKJoGYusUF
- Página del lanzamiento (pump.fun): https://pump.fun/coin/FZn8YubMe7q8GKQGB4SKr4gPxYczi2v7asu4sxnWpump
- Datos para comparar: mint authority / freeze authority: revocada / revocada · holders 5.315 · top-10 13,08% (consulta 06/12/2026 23:44 UTC)
- [P] enlaces de swap con el par precargado: pendientes de verificación manual de Dirección (doc 24 §1.5); hasta entonces, sitio oficial + mint para pegar

---

## 📊 2. Identificación del activo

| Campo | Valor | Fuente / momento |
|---|---|---|
| Nombre / symbol | New York Slut Exchange / NYSE | registro de la detección (trending) |
| Mint / contrato | `FZn8YubMe7q8GKQGB4SKr4gPxYczi2v7asu4sxnWpump` | registro de la detección |
| Chain / DEX / par | Solana / pumpswap / `9KU1S9UT4VAy5jRGaA1NAbfjJzfudQvCekkKJoGYusUF` | DexScreener, al detectar (2 par(es) en la consulta 06/12/2026 23:44 UTC) |
| Deployer | `ExxbX1xypfBqtd9BAQZy1c3dZKdDrhcWPJWX8XzNrgrt` | RugCheck `creator` |
| Par creado | 06/12/2026 17:11 UTC | DexScreener `pairCreatedAt` |
| Edad del par al detectar / al alertar / ahora | 6,5 h / 6,5 h / 6,5 h | cálculo con `pairCreatedAt` |
| Mint / freeze authority | revocada / revocada | RugCheck y GoPlus, consulta 06/12/2026 23:44 UTC |
| Holders / top-10 | 5.315 / 13,08% | RugCheck `totalHolders` y suma de `topHolders[:10].pct`, consulta 06/12/2026 23:44 UTC |
| Holders efectivos del top-10 | 1,3 | (Σp)² / Σp² sobre el top-10 de RugCheck: 10 = los diez con el mismo peso; 1 = uno concentra todo |
| Liquidez bloqueada | pump_fun_amm 100% | RugCheck `markets[].lp.lpLockedPct`, consulta 06/12/2026 23:44 UTC |
| Etiquetas de RugCheck | ninguna | RugCheck `risks[].name` (texto de la fuente), consulta 06/12/2026 23:44 UTC |
| Links | DexScreener: https://dexscreener.com/solana/9KU1S9UT4VAy5jRGaA1NAbfjJzfudQvCekkKJoGYusUF · Solscan: https://solscan.io/token/FZn8YubMe7q8GKQGB4SKr4gPxYczi2v7asu4sxnWpump · pump.fun: https://pump.fun/coin/FZn8YubMe7q8GKQGB4SKr4gPxYczi2v7asu4sxnWpump · web: https://newyorksluts.lol · twitter: https://x.com/newyorkslutsol | consulta 06/12/2026 23:44 UTC |

---

## 🧬 3. Naturaleza del activo

- **Tipo:** Memecoin (grupo a: memecoins micro-cap, doc 23) · origen: lanzada en pump.fun, migrada a pumpswap
- **Categoría / narrativa:** n/d (CoinGecko sin ficha para este contrato; sin narrativa en el registro curado)
- **Qué promete / qué representa:** sin descripción publicada (RugCheck `fileMeta.description` (metadata del token), consulta 06/12/2026 23:44 UTC)
- **Historia:**
  - Par creado el 06/12/2026 17:11 UTC (DexScreener `pairCreatedAt`).
  - Detectado el 06/12/2026 23:43 UTC, con el par a 6,5 h de creado: precio $0,0001040, mcap $104.096, liquidez $21.462.
  - Velas de 1 h de GeckoTerminal (7, desde 06/12/2026 17:00 UTC): apertura $0,00003158 · máximo $0,0002617 (06/12/2026 18:00 UTC) · mínimo $0,00002927 (06/12/2026 22:00 UTC) · último cierre $0,00009454.
  - En la consulta 06/12/2026 23:44 UTC: precio $0,00009798, liquidez $20.785, FDV $97.987.

---

## 🔬 4. Método científico aplicado

**Score:** suma de componentes de `script_82.score_token`, recortada a 0–100. Registrado con el scorer **7.2.1**; vigente: **7.2.1**. Tabla de componentes: Anexo C del doc 24.

**Datos de entrada** (DexScreener vía script_82, al detectar: 06/12/2026 23:43 UTC):

| Dato | Valor |
|---|---|
| Precio | $0,0001040 |
| Liquidez | $21.462 |
| MCap | $104.096 |
| Volumen 24 h | $765.689 |
| Cambio 24 h | +227% |
| Cambio m5 / h1 | +17,0% / +234,0% |
| Volumen m5 / h1 | $3.590 / $62.573 |
| Trades m5 (compras / ventas) | 162 / 168 |
| Edad del par | 6,5 h |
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
| Score del feed | score WS × 0,3 | WS 78 × 0,3 | +23,3 |
| MCap | ≥ $100K | $104.096 | +15 |
| Volumen 24 h | ≥ $100K | $765.689 | +15 |
| Momentum | m5 > 0 y h1 > 0 (par maduro) | m5 +17,0% · h1 +234,0% | +20 |
| Volumen m5 | > $1K (par maduro) | $3.590 | +10 |
| Liquidez | ≥ $20K | $21.462 | +5 |
| Cambio 24 h | ≥ +50% | +227% | +10 |
| **Total** | recortado a 0–100 |  | **98** |

**Recalculado con el scorer vigente 7.2.1** sobre los mismos datos (reloj fijado en 2026-12-06T23:43:50+00:00, sin estado previo): **98** · motivos: WS score alto, MCap > $100K, Volumen alto, Momentum corto+medio positivo, Volumen activo m5 (>$1K), Liquidez mínima, Pump 24h.

**Población** (scorer 7.2.1, 02_Analisis/shadow_v4/_accumulated.json): 119 de 48.014 tokens analizados (0,25%) quedan ≥ 56. Con score 98, este activo queda en el percentil 99,9 de esa población.
**Baseline de la primaria:** 10,5% (tasa de la población sin filtro, doc 22 §1.1).

---

## ⏱️ 6. Vigencia estimada

- **Ventana operativa:** < 48 h desde 06/12/2026 23:44 UTC, hasta 08/12/2026 23:44 UTC · vigente: quedan 48,0 h.
- **Aceleración al detectar:** cambio m5 +17,0% · h1 +234,0% · h24 +227% · volumen m5/h1 0,06 · edad del par 6,5 h.
- **Precio de entrada** (alerta): $0,0001040.
- **Consulta 06/12/2026 23:44 UTC:** $0,00009798 (-5,8% vs la entrada).
- **Métrica dual de este activo:** n/d (sin consulta de velas).
- **Duración histórica de eventos similares** (aciertos primarios del legado v7.1, n = 38 de 75 con velas, medianas): máximo +113% · mínimo posterior -99,6% · último precio a 48 h -99,5%.

---

## 📚 7. Fuentes verificables

- **Registro de la detección:** `02_Analisis/alerts/alert_FZn8YubMe7q8GKQGB4SKr4gPxYczi2v7asu4sxnWpump_2026-12-06_234402.json` · blob `bacf92e2650126a0e793e765c0e0e4f5b1f7e7a8` · commit pendiente (archivo sin commitear)
- **Archivo de la corrida:** `01_Datos_Crudos/final_detection/detection_2026-12-06_233843.json` · blob `f95a8371cabd4dbd87d18859513037f33730dbb3` · commit pendiente (archivo sin commitear)
- **Alerta:** `02_Analisis/alerts/_all_alerts.json`, timestamp `2026-12-06_234402`, status `active_tracking`.
- **Consultas:**
  - DexScreener (vía script_82): https://api.dexscreener.com/latest/dex/tokens/FZn8YubMe7q8GKQGB4SKr4gPxYczi2v7asu4sxnWpump · registro · 06/12/2026 23:43 UTC
  - DexScreener: https://api.dexscreener.com/latest/dex/tokens/FZn8YubMe7q8GKQGB4SKr4gPxYczi2v7asu4sxnWpump · HTTP 200 · 06/12/2026 23:44 UTC
  - RugCheck: https://api.rugcheck.xyz/v1/tokens/FZn8YubMe7q8GKQGB4SKr4gPxYczi2v7asu4sxnWpump/report · HTTP 200 · 06/12/2026 23:44 UTC
  - GoPlus: https://api.gopluslabs.io/api/v1/solana/token_security?contract_addresses=FZn8YubMe7q8GKQGB4SKr4gPxYczi2v7asu4sxnWpump · HTTP 200 · 06/12/2026 23:44 UTC
  - GeckoTerminal (velas 1 h): https://api.geckoterminal.com/api/v2/networks/solana/pools/9KU1S9UT4VAy5jRGaA1NAbfjJzfudQvCekkKJoGYusUF/ohlcv/hour?limit=1000 · HTTP 200 · 06/12/2026 23:44 UTC
  - CoinGecko (ficha por contrato): https://api.coingecko.com/api/v3/coins/solana/contract/FZn8YubMe7q8GKQGB4SKr4gPxYczi2v7asu4sxnWpump · HTTP 404 · 06/12/2026 23:44 UTC
  - Binance (data-api): https://data-api.binance.vision/api/v3/exchangeInfo?symbol=NYSEUSDT · HTTP 400 · 06/12/2026 23:44 UTC
  - Coinbase (API pública): https://api.exchange.coinbase.com/products/NYSE-USD · HTTP 404 · 06/12/2026 23:44 UTC
- **Consistencia entre fuentes** (diferencia relativa):
  - Liquidez DexScreener vs RugCheck: $20.785 vs $20.387 → 1,92%
  - Precio DexScreener vs último cierre 1 h de GeckoTerminal: $0,00009798 vs $0,00009454 → 3,51%
- **Auditar el score** (desde la raíz del repo; reloj fijado en el momento de la detección):

  ```bash
  python -c "import json,importlib.util as u;from unittest import mock;s=u.spec_from_file_location('s82','04_Config/scripts/script_82_final_detection.py');m=u.module_from_spec(s);s.loader.exec_module(m);d=json.load(open('02_Analisis/alerts/alert_FZn8YubMe7q8GKQGB4SKr4gPxYczi2v7asu4sxnWpump_2026-12-06_234402.json',encoding='utf-8'));d=d.get('FZn8YubMe7q8GKQGB4SKr4gPxYczi2v7asu4sxnWpump',d);p=mock.patch('time.time',return_value=1796600630);p.start();print(m.SCORING_VERSION,m.score_token(d['token'],d.get('dexscreener')))"
  ```

- **Regenerar este dossier:** `python 04_Config/scripts/script_113_dossier_builder.py --mint FZn8YubMe7q8GKQGB4SKr4gPxYczi2v7asu4sxnWpump --chain solana --stdout`
- **Métrica dual de todas las alertas en sombra:** `python 04_Config/scripts/monitor_shadow.py`
- **Dossier:** versión 1.0 · armado 06/12/2026 23:44 UTC · modo live · huella de los datos de entrada (SHA-256 de `inputs` del .json): `5fee7fb3a0c571a9…`
