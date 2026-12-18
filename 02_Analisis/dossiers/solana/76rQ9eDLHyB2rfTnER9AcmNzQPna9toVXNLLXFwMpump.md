# Air Katakana (KATAKANA) — dossier

🎴 Memecoin en Solana (lanzada en pump.fun, migrada a pumpswap) · precio $0,00008769 · liquidez $20.832 · mcap $87.695 (al detectar)  
Detectado el 18/12/2026 02:49 UTC por: WS score alto, MCap > $50K, Volumen masivo (score 98, scorer 7.2.1)  
Cómo adquirirlo: Phantom → Jupiter · slippage 10%  
Ventana de la señal: hasta el 20/12/2026 02:49 UTC (< 48 h) · vigente: quedan 48,0 h  
Material educativo y documentación del método. No es asesoría financiera.  

---

## 🛒 1. Cómo adquirir KATAKANA

Estudio de cómo se adquiere KATAKANA, con los datos de su par.

**Ruta en Solana:** Phantom (https://phantom.app) o Solflare (https://solflare.com) → fondear con SOL o USDC → Jupiter (https://jup.ag) · alternativas: Raydium (https://raydium.io), Orca (https://www.orca.so)

La liquidez principal está en **pumpswap**; un agregador como Jupiter enruta la orden hacia ese pool.

Ruta por exchange centralizado: no cotiza en Binance ni en Coinbase (consulta 18/12/2026 02:50 UTC; CoinGecko sin ficha para este contrato).

### 1.1 Estudio de liquidez del par

| Momento | Pool principal | Liquidez (L) | Slippage sugerido | Impacto $100 | Impacto $1.000 | Impacto $10.000 | Orden con prima 1% | Orden con prima 3% |
|---|---|---|---|---|---|---|---|---|
| al detectar · 18/12/2026 02:49 UTC | pumpswap `5EK7Gf8…JLCr` | $20.832 | 10% | 0,960% | 9,601% | 96,006% | $104 | $312 |
| consulta 18/12/2026 02:49 UTC | pumpswap `5EK7Gf8…JLCr` | $20.548 | 10% | 0,973% | 9,733% | 97,332% | $103 | $308 |

Modelo: pool de producto constante sin comisiones, con la mitad de L del lado cotizado. La prima del precio promedio de ejecución sobre el spot es **2Δ/L**; el tamaño con prima x es **Δ = x·L/2**. Un agregador puede repartir la orden entre pools. Sin L conocida (bonding curve), el monto exacto lo muestra el DEX. Slippage por tramo de L [H, doc 24 §1.2].

### 1.2 Pasos

1. Instalar la wallet: Phantom (https://phantom.app) o Solflare (https://solflare.com)
2. Fondearla con SOL o USDC, comprados en Binance, Coinbase o Kraken y enviados a la dirección de la wallet. Dejar un resto de SOL para las comisiones de red
3. Conectar la wallet a Jupiter (https://jup.ag); la liquidez principal está en pumpswap
4. Pegar el mint y verificar que coincide carácter por carácter: `76rQ9eDLHyB2rfTnER9AcmNzQPna9toVXNLLXFwMpump`
5. Configurar el slippage: 10% (liquidez $20.548, consulta 18/12/2026 02:49 UTC)
6. Verificar el contrato en Solscan (https://solscan.io/token/76rQ9eDLHyB2rfTnER9AcmNzQPna9toVXNLLXFwMpump) y el par en DexScreener (https://dexscreener.com/solana/5EK7Gf8sjuPFT1U3ZfbN5Q8boffmdJHU9rhdc6sDJLCr); mint authority / freeze authority: revocada / revocada · holders 4.442 · top-10 82,46% (consulta 18/12/2026 02:49 UTC)
7. Ejecutar el swap
8. Confirmar la transacción en Solscan. Si el token no aparece en la wallet, agregarlo pegando el mint

### 1.3 Verificación previa

- Contrato en Solscan: https://solscan.io/token/76rQ9eDLHyB2rfTnER9AcmNzQPna9toVXNLLXFwMpump
- Par en DexScreener: https://dexscreener.com/solana/5EK7Gf8sjuPFT1U3ZfbN5Q8boffmdJHU9rhdc6sDJLCr
- Página del lanzamiento (pump.fun): https://pump.fun/coin/76rQ9eDLHyB2rfTnER9AcmNzQPna9toVXNLLXFwMpump
- Datos para comparar: mint authority / freeze authority: revocada / revocada · holders 4.442 · top-10 82,46% (consulta 18/12/2026 02:49 UTC)
- [P] enlaces de swap con el par precargado: pendientes de verificación manual de Dirección (doc 24 §1.5); hasta entonces, sitio oficial + mint para pegar

---

## 📊 2. Identificación del activo

| Campo | Valor | Fuente / momento |
|---|---|---|
| Nombre / symbol | Air Katakana / KATAKANA | registro de la detección (trending) |
| Mint / contrato | `76rQ9eDLHyB2rfTnER9AcmNzQPna9toVXNLLXFwMpump` | registro de la detección |
| Chain / DEX / par | Solana / pumpswap / `5EK7Gf8sjuPFT1U3ZfbN5Q8boffmdJHU9rhdc6sDJLCr` | DexScreener, al detectar (24 par(es) en la consulta 18/12/2026 02:49 UTC) |
| Deployer | `3Zun6BB8mThVAbWmvgDtztahqtQ1u4EZywrqfcWPMSV6` | RugCheck `creator` |
| Par creado | 17/12/2026 21:32 UTC | DexScreener `pairCreatedAt` |
| Edad del par al detectar / al alertar / ahora | 5,3 h / 5,3 h / 5,3 h | cálculo con `pairCreatedAt` |
| Mint / freeze authority | revocada / revocada | RugCheck y GoPlus, consulta 18/12/2026 02:49 UTC |
| Holders / top-10 | 4.442 / 82,46% | RugCheck `totalHolders` y suma de `topHolders[:10].pct`, consulta 18/12/2026 02:49 UTC |
| Holders efectivos del top-10 | 5,6 | (Σp)² / Σp² sobre el top-10 de RugCheck: 10 = los diez con el mismo peso; 1 = uno concentra todo |
| Liquidez bloqueada | pump_fun_amm 100%; meteoraDlmm 0%; meteora_damm_v2 0%; meteoraDlmm 0%; meteora_damm_v2 0% | RugCheck `markets[].lp.lpLockedPct`, consulta 18/12/2026 02:49 UTC |
| Etiquetas de RugCheck | ninguna | RugCheck `risks[].name` (texto de la fuente), consulta 18/12/2026 02:49 UTC |
| Links | DexScreener: https://dexscreener.com/solana/5EK7Gf8sjuPFT1U3ZfbN5Q8boffmdJHU9rhdc6sDJLCr · Solscan: https://solscan.io/token/76rQ9eDLHyB2rfTnER9AcmNzQPna9toVXNLLXFwMpump · pump.fun: https://pump.fun/coin/76rQ9eDLHyB2rfTnER9AcmNzQPna9toVXNLLXFwMpump · web / Telegram / X: no publicados en DexScreener | consulta 18/12/2026 02:49 UTC |

---

## 🧬 3. Naturaleza del activo

- **Tipo:** Memecoin (grupo a: memecoins micro-cap, doc 23) · origen: lanzada en pump.fun, migrada a pumpswap
- **Categoría / narrativa:** n/d (CoinGecko sin ficha para este contrato; sin narrativa en el registro curado)
- **Qué promete / qué representa:** sin descripción publicada (RugCheck `fileMeta.description` (metadata del token), consulta 18/12/2026 02:49 UTC)
- **Historia:**
  - Par creado el 17/12/2026 21:32 UTC (DexScreener `pairCreatedAt`).
  - Detectado el 18/12/2026 02:49 UTC, con el par a 5,3 h de creado: precio $0,00008769, mcap $87.695, liquidez $20.832.
  - Velas de 1 h de GeckoTerminal (6, desde 17/12/2026 21:00 UTC): apertura $0,00002417 · máximo $0,0002181 (17/12/2026 21:00 UTC) · mínimo $0,00001730 (18/12/2026 00:00 UTC) · último cierre $0,00008586.
  - En la consulta 18/12/2026 02:49 UTC: precio $0,00008510, liquidez $20.548, FDV $85.105.

---

## 🔬 4. Método científico aplicado

**Score:** suma de componentes de `script_82.score_token`, recortada a 0–100. Registrado con el scorer **7.2.1**; vigente: **7.2.1**. Tabla de componentes: Anexo C del doc 24.

**Datos de entrada** (DexScreener vía script_82, al detectar: 18/12/2026 02:49 UTC):

| Dato | Valor |
|---|---|
| Precio | $0,00008769 |
| Liquidez | $20.832 |
| MCap | $87.695 |
| Volumen 24 h | $1.655.812 |
| Cambio 24 h | +263% |
| Cambio m5 / h1 | +18,0% / +150,0% |
| Volumen m5 / h1 | $3.157 / $33.608 |
| Trades m5 (compras / ventas) | 59 / 58 |
| Edad del par | 5,3 h |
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
| MCap | ≥ $50K | $87.695 | +10 |
| Volumen 24 h | ≥ $1M | $1.655.812 | +20 |
| Momentum | m5 > 0 y h1 > 0 (par maduro) | m5 +18,0% · h1 +150,0% | +20 |
| Volumen m5 | > $1K (par maduro) | $3.157 | +10 |
| Liquidez | ≥ $20K | $20.832 | +5 |
| Cambio 24 h | ≥ +50% | +263% | +10 |
| **Total** | recortado a 0–100 |  | **98** |

**Recalculado con el scorer vigente 7.2.1** sobre los mismos datos (reloj fijado en 2026-12-18T02:49:41+00:00, sin estado previo): **98** · motivos: WS score alto, MCap > $50K, Volumen masivo, Momentum corto+medio positivo, Volumen activo m5 (>$1K), Liquidez mínima, Pump 24h.

**Población** (scorer 7.2.1, 02_Analisis/shadow_v4/_accumulated.json): 133 de 48.338 tokens analizados (0,28%) quedan ≥ 56. Con score 98, este activo queda en el percentil 99,9 de esa población.
**Baseline de la primaria:** 10,5% (tasa de la población sin filtro, doc 22 §1.1).

---

## ⏱️ 6. Vigencia estimada

- **Ventana operativa:** < 48 h desde 18/12/2026 02:49 UTC, hasta 20/12/2026 02:49 UTC · vigente: quedan 48,0 h.
- **Aceleración al detectar:** cambio m5 +18,0% · h1 +150,0% · h24 +263% · volumen m5/h1 0,09 · edad del par 5,3 h.
- **Precio de entrada** (alerta): $0,00008769.
- **Consulta 18/12/2026 02:49 UTC:** $0,00008510 (-3,0% vs la entrada).
- **Métrica dual de este activo:** n/d (sin consulta de velas).
- **Duración histórica de eventos similares** (aciertos primarios del legado v7.1, n = 38 de 75 con velas, medianas): máximo +113% · mínimo posterior -99,6% · último precio a 48 h -99,5%.

---

## 📚 7. Fuentes verificables

- **Registro de la detección:** `02_Analisis/alerts/alert_76rQ9eDLHyB2rfTnER9AcmNzQPna9toVXNLLXFwMpump_2026-12-18_024955.json` · blob `43f665e3653c773aecd2014e9affcc6afeec1ec0` · commit pendiente (archivo sin commitear)
- **Archivo de la corrida:** `01_Datos_Crudos/final_detection/detection_2026-12-18_024436.json` · blob `c6f30751384239f6000cbbc757d560b7ce642510` · commit pendiente (archivo sin commitear)
- **Alerta:** `02_Analisis/alerts/_all_alerts.json`, timestamp `2026-12-18_024955`, status `active_tracking`.
- **Consultas:**
  - DexScreener (vía script_82): https://api.dexscreener.com/latest/dex/tokens/76rQ9eDLHyB2rfTnER9AcmNzQPna9toVXNLLXFwMpump · registro · 18/12/2026 02:49 UTC
  - DexScreener: https://api.dexscreener.com/latest/dex/tokens/76rQ9eDLHyB2rfTnER9AcmNzQPna9toVXNLLXFwMpump · HTTP 200 · 18/12/2026 02:49 UTC
  - RugCheck: https://api.rugcheck.xyz/v1/tokens/76rQ9eDLHyB2rfTnER9AcmNzQPna9toVXNLLXFwMpump/report · HTTP 200 · 18/12/2026 02:49 UTC
  - GoPlus: https://api.gopluslabs.io/api/v1/solana/token_security?contract_addresses=76rQ9eDLHyB2rfTnER9AcmNzQPna9toVXNLLXFwMpump · HTTP 200 · 18/12/2026 02:49 UTC
  - GeckoTerminal (velas 1 h): https://api.geckoterminal.com/api/v2/networks/solana/pools/5EK7Gf8sjuPFT1U3ZfbN5Q8boffmdJHU9rhdc6sDJLCr/ohlcv/hour?limit=1000 · HTTP 200 · 18/12/2026 02:50 UTC
  - CoinGecko (ficha por contrato): https://api.coingecko.com/api/v3/coins/solana/contract/76rQ9eDLHyB2rfTnER9AcmNzQPna9toVXNLLXFwMpump · HTTP 404 · 18/12/2026 02:50 UTC
  - Binance (data-api): https://data-api.binance.vision/api/v3/exchangeInfo?symbol=KATAKANAUSDT · HTTP 400 · 18/12/2026 02:50 UTC
  - Coinbase (API pública): https://api.exchange.coinbase.com/products/KATAKANA-USD · HTTP 404 · 18/12/2026 02:50 UTC
- **Consistencia entre fuentes** (diferencia relativa):
  - Liquidez DexScreener vs RugCheck: $20.548 vs $12.199 → 40,63%
  - Precio DexScreener vs último cierre 1 h de GeckoTerminal: $0,00008510 vs $0,00008586 → 0,88%
- **Auditar el score** (desde la raíz del repo; reloj fijado en el momento de la detección):

  ```bash
  python -c "import json,importlib.util as u;from unittest import mock;s=u.spec_from_file_location('s82','04_Config/scripts/script_82_final_detection.py');m=u.module_from_spec(s);s.loader.exec_module(m);d=json.load(open('02_Analisis/alerts/alert_76rQ9eDLHyB2rfTnER9AcmNzQPna9toVXNLLXFwMpump_2026-12-18_024955.json',encoding='utf-8'));d=d.get('76rQ9eDLHyB2rfTnER9AcmNzQPna9toVXNLLXFwMpump',d);p=mock.patch('time.time',return_value=1797562181);p.start();print(m.SCORING_VERSION,m.score_token(d['token'],d.get('dexscreener')))"
  ```

- **Regenerar este dossier:** `python 04_Config/scripts/script_113_dossier_builder.py --mint 76rQ9eDLHyB2rfTnER9AcmNzQPna9toVXNLLXFwMpump --chain solana --stdout`
- **Métrica dual de todas las alertas en sombra:** `python 04_Config/scripts/monitor_shadow.py`
- **Dossier:** versión 1.0 · armado 18/12/2026 02:50 UTC · modo live · huella de los datos de entrada (SHA-256 de `inputs` del .json): `e2630b4d26fb242a…`
