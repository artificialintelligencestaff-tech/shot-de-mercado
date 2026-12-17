# George The Hare (George) — dossier

🎴 Memecoin en Solana (lanzada en pump.fun, migrada a pumpswap) · precio $0,000001775 · liquidez $1.838 · mcap $1.773 (al detectar)  
Detectado el 17/12/2026 19:15 UTC por: WS score alto, MCap bajo, Volumen alto (score 100, scorer 7.2.1+early-0.2)  
Cómo adquirirlo: Phantom → Jupiter · slippage 10%  
Ventana de la señal: hasta el 19/12/2026 19:15 UTC (< 48 h) · vigente: quedan 46,9 h  
Material educativo y documentación del método. No es asesoría financiera.  

---

## 🛒 1. Cómo adquirir George

Estudio de cómo se adquiere George, con los datos de su par.

**Ruta en Solana:** Phantom (https://phantom.app) o Solflare (https://solflare.com) → fondear con SOL o USDC → Jupiter (https://jup.ag) · alternativas: Raydium (https://raydium.io), Orca (https://www.orca.so)

La liquidez principal está en **pumpswap**; un agregador como Jupiter enruta la orden hacia ese pool.

Ruta por exchange centralizado: no cotiza en Binance ni en Coinbase (consulta 17/12/2026 20:18 UTC; CoinGecko sin ficha para este contrato).

### 1.1 Estudio de liquidez del par

| Momento | Pool principal | Liquidez (L) | Slippage sugerido | Impacto $100 | Impacto $1.000 | Impacto $10.000 | Orden con prima 1% | Orden con prima 3% |
|---|---|---|---|---|---|---|---|---|
| al detectar · 17/12/2026 19:15 UTC | pumpswap `FQeJgXy…6SCX` | $1.838 | 10% | 10,880% | 108,800% | 1.087,997% | $9 | $28 |
| consulta 17/12/2026 20:18 UTC | pumpswap `FQeJgXy…6SCX` | $1.762 | 10% | 11,350% | 113,502% | 1.135,016% | $9 | $26 |

Modelo: pool de producto constante sin comisiones, con la mitad de L del lado cotizado. La prima del precio promedio de ejecución sobre el spot es **2Δ/L**; el tamaño con prima x es **Δ = x·L/2**. Un agregador puede repartir la orden entre pools. Sin L conocida (bonding curve), el monto exacto lo muestra el DEX. Slippage por tramo de L [H, doc 24 §1.2].

### 1.2 Pasos

1. Instalar la wallet: Phantom (https://phantom.app) o Solflare (https://solflare.com)
2. Fondearla con SOL o USDC, comprados en Binance, Coinbase o Kraken y enviados a la dirección de la wallet. Dejar un resto de SOL para las comisiones de red
3. Conectar la wallet a Jupiter (https://jup.ag); la liquidez principal está en pumpswap
4. Pegar el mint y verificar que coincide carácter por carácter: `3gz24FgWqr9cDu76kRBBT9wRTpFmQKdzfVJ88QEApump`
5. Configurar el slippage: 10% (liquidez $1.762, consulta 17/12/2026 20:18 UTC)
6. Verificar el contrato en Solscan (https://solscan.io/token/3gz24FgWqr9cDu76kRBBT9wRTpFmQKdzfVJ88QEApump) y el par en DexScreener (https://dexscreener.com/solana/FQeJgXyaMgRrPoJP48UbCDFcVrvfvBWizSvF6teV6SCX); mint authority / freeze authority: revocada / revocada · holders 2.070 · top-10 94,06% (consulta 17/12/2026 20:18 UTC)
7. Ejecutar el swap
8. Confirmar la transacción en Solscan. Si el token no aparece en la wallet, agregarlo pegando el mint

### 1.3 Verificación previa

- Contrato en Solscan: https://solscan.io/token/3gz24FgWqr9cDu76kRBBT9wRTpFmQKdzfVJ88QEApump
- Par en DexScreener: https://dexscreener.com/solana/FQeJgXyaMgRrPoJP48UbCDFcVrvfvBWizSvF6teV6SCX
- Página del lanzamiento (pump.fun): https://pump.fun/coin/3gz24FgWqr9cDu76kRBBT9wRTpFmQKdzfVJ88QEApump
- Datos para comparar: mint authority / freeze authority: revocada / revocada · holders 2.070 · top-10 94,06% (consulta 17/12/2026 20:18 UTC)
- [P] enlaces de swap con el par precargado: pendientes de verificación manual de Dirección (doc 24 §1.5); hasta entonces, sitio oficial + mint para pegar

---

## 📊 2. Identificación del activo

| Campo | Valor | Fuente / momento |
|---|---|---|
| Nombre / symbol | George The Hare / George | registro de la detección (trending) |
| Mint / contrato | `3gz24FgWqr9cDu76kRBBT9wRTpFmQKdzfVJ88QEApump` | registro de la detección |
| Chain / DEX / par | Solana / pumpswap / `FQeJgXyaMgRrPoJP48UbCDFcVrvfvBWizSvF6teV6SCX` | DexScreener, al detectar (10 par(es) en la consulta 17/12/2026 20:18 UTC) |
| Deployer | `5HZyfKCgWUHLE8YHu69g9riyfv7K4KL4CYQqyqb6py25` | RugCheck `creator` |
| Par creado | 17/12/2026 15:49 UTC | DexScreener `pairCreatedAt` |
| Edad del par al detectar / al alertar / ahora | 3,4 h / 3,4 h / 4,5 h | cálculo con `pairCreatedAt` |
| Mint / freeze authority | revocada / revocada | RugCheck y GoPlus, consulta 17/12/2026 20:18 UTC |
| Holders / top-10 | 2.070 / 94,06% | RugCheck `totalHolders` y suma de `topHolders[:10].pct`, consulta 17/12/2026 20:18 UTC |
| Holders efectivos del top-10 | 1,3 | (Σp)² / Σp² sobre el top-10 de RugCheck: 10 = los diez con el mismo peso; 1 = uno concentra todo |
| Liquidez bloqueada | pump_fun_amm 100%; meteoraDlmm 0%; meteora_damm_v2 0% | RugCheck `markets[].lp.lpLockedPct`, consulta 17/12/2026 20:18 UTC |
| Etiquetas de RugCheck | «Low Liquidity» | RugCheck `risks[].name` (texto de la fuente), consulta 17/12/2026 20:18 UTC |
| Links | DexScreener: https://dexscreener.com/solana/FQeJgXyaMgRrPoJP48UbCDFcVrvfvBWizSvF6teV6SCX · Solscan: https://solscan.io/token/3gz24FgWqr9cDu76kRBBT9wRTpFmQKdzfVJ88QEApump · pump.fun: https://pump.fun/coin/3gz24FgWqr9cDu76kRBBT9wRTpFmQKdzfVJ88QEApump · web / Telegram / X: no publicados en DexScreener | consulta 17/12/2026 20:18 UTC |

---

## 🧬 3. Naturaleza del activo

- **Tipo:** Memecoin (grupo a: memecoins micro-cap, doc 23) · origen: lanzada en pump.fun, migrada a pumpswap
- **Categoría / narrativa:** n/d (CoinGecko sin ficha para este contrato; sin narrativa en el registro curado)
- **Qué promete / qué representa:** sin descripción publicada (RugCheck `fileMeta.description` (metadata del token), consulta 17/12/2026 20:18 UTC)
- **Historia:**
  - Par creado el 17/12/2026 15:49 UTC (DexScreener `pairCreatedAt`).
  - Detectado el 17/12/2026 19:15 UTC, con el par a 3,4 h de creado: precio $0,000001775, mcap $1.773, liquidez $1.838.
  - Velas de 1 h de GeckoTerminal (5, desde 17/12/2026 15:00 UTC): apertura $0,00002300 · máximo $0,0001589 (17/12/2026 15:00 UTC) · mínimo $0,000001683 (17/12/2026 19:00 UTC) · último cierre $0,000001685.
  - En la consulta 17/12/2026 20:18 UTC: precio $0,000001682, liquidez $1.762, FDV $1.681.

---

## 🔬 4. Método científico aplicado

**Score:** suma de componentes de `script_82.score_token`, recortada a 0–100. Registrado con el scorer **7.2.1+early-0.2**; vigente: **7.2.1**. Tabla de componentes: Anexo C del doc 24.

**Datos de entrada** (DexScreener vía script_82, al detectar: 17/12/2026 19:15 UTC):

| Dato | Valor |
|---|---|
| Precio | $0,000001775 |
| Liquidez | $1.838 |
| MCap | $1.773 |
| Volumen 24 h | $569.333 |
| Cambio 24 h | -92% |
| Cambio m5 / h1 | +2,1% / +0,6% |
| Volumen m5 / h1 | $3 / $7 |
| Trades m5 (compras / ventas) | 1 / 0 |
| Edad del par | 3,4 h |
| Score del feed (WS) | 75 |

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

Desglose no reproducible desde los motivos registrados (suma 100 vs score 100; motivos sin regla: Anticipación (lib_early_signals early-0.2): +3 — volume_acceleration: vol 5 min ×5.7 la tasa horaria → +3): no se publica.

**Recalculado con el scorer vigente 7.2.1** sobre los mismos datos (reloj fijado en 2026-12-17T19:15:03+00:00, sin estado previo): **100** · motivos: WS score alto, MCap bajo, Volumen alto, Volumen en aceleración (5m/1h > 25%), Buy pressure >60%, Momentum corto+medio positivo, Edge temprano (<4h), Liquidez baja, Dump 24h.

**Población** (scorer 7.2.1, 02_Analisis/shadow_v4/_accumulated.json): 130 de 48.312 tokens analizados (0,27%) quedan ≥ 56. Con score 100, este activo queda en el percentil 99,9 de esa población.
**Baseline de la primaria:** 10,5% (tasa de la población sin filtro, doc 22 §1.1).

---

## ⏱️ 6. Vigencia estimada

- **Ventana operativa:** < 48 h desde 17/12/2026 19:15 UTC, hasta 19/12/2026 19:15 UTC · vigente: quedan 46,9 h.
- **Aceleración al detectar:** cambio m5 +2,1% · h1 +0,6% · h24 -92% · volumen m5/h1 0,47 · edad del par 3,4 h.
- **Precio de entrada** (alerta): $0,000001775.
- **Consulta 17/12/2026 20:18 UTC:** $0,000001682 (-5,2% vs la entrada).
- **Métrica dual de este activo:** n/d (sin consulta de velas).
- **Duración histórica de eventos similares** (aciertos primarios del legado v7.1, n = 38 de 75 con velas, medianas): máximo +113% · mínimo posterior -99,6% · último precio a 48 h -99,5%.

---

## 📚 7. Fuentes verificables

- **Registro de la detección:** `02_Analisis/alerts/alert_3gz24FgWqr9cDu76kRBBT9wRTpFmQKdzfVJ88QEApump_2026-12-17_191503.json` · blob `57bfd07ef1e29854d165f24db3a758f233ea2a54` · commit `ad450d6` (2026-12-17T19:59:33Z)
- **Alerta:** `02_Analisis/alerts/_all_alerts.json`, timestamp `2026-12-17_191503`, status `active_tracking`.
- **Consultas:**
  - DexScreener (vía script_82): https://api.dexscreener.com/latest/dex/tokens/3gz24FgWqr9cDu76kRBBT9wRTpFmQKdzfVJ88QEApump · registro · 17/12/2026 19:15 UTC
  - DexScreener: https://api.dexscreener.com/latest/dex/tokens/3gz24FgWqr9cDu76kRBBT9wRTpFmQKdzfVJ88QEApump · HTTP 200 · 17/12/2026 20:18 UTC
  - RugCheck: https://api.rugcheck.xyz/v1/tokens/3gz24FgWqr9cDu76kRBBT9wRTpFmQKdzfVJ88QEApump/report · HTTP 200 · 17/12/2026 20:18 UTC
  - GoPlus: https://api.gopluslabs.io/api/v1/solana/token_security?contract_addresses=3gz24FgWqr9cDu76kRBBT9wRTpFmQKdzfVJ88QEApump · HTTP 200 · 17/12/2026 20:18 UTC
  - GeckoTerminal (velas 1 h): https://api.geckoterminal.com/api/v2/networks/solana/pools/FQeJgXyaMgRrPoJP48UbCDFcVrvfvBWizSvF6teV6SCX/ohlcv/hour?limit=1000 · HTTP 200 · 17/12/2026 20:18 UTC
  - CoinGecko (ficha por contrato): https://api.coingecko.com/api/v3/coins/solana/contract/3gz24FgWqr9cDu76kRBBT9wRTpFmQKdzfVJ88QEApump · HTTP 404 · 17/12/2026 20:18 UTC
  - Binance (data-api): https://data-api.binance.vision/api/v3/exchangeInfo?symbol=GEORGEUSDT · HTTP 400 · 17/12/2026 20:18 UTC
  - Coinbase (API pública): https://api.exchange.coinbase.com/products/GEORGE-USD · HTTP 404 · 17/12/2026 20:18 UTC
- **Consistencia entre fuentes** (diferencia relativa):
  - Liquidez DexScreener vs RugCheck: $1.762 vs $1.856 → 5,06%
  - Precio DexScreener vs último cierre 1 h de GeckoTerminal: $0,000001682 vs $0,000001685 → 0,16%
- **Auditar el score** (desde la raíz del repo; reloj fijado en el momento de la detección):

  ```bash
  python -c "import json,importlib.util as u;from unittest import mock;s=u.spec_from_file_location('s82','04_Config/scripts/script_82_final_detection.py');m=u.module_from_spec(s);s.loader.exec_module(m);d=json.load(open('02_Analisis/alerts/alert_3gz24FgWqr9cDu76kRBBT9wRTpFmQKdzfVJ88QEApump_2026-12-17_191503.json',encoding='utf-8'));d=d.get('3gz24FgWqr9cDu76kRBBT9wRTpFmQKdzfVJ88QEApump',d);p=mock.patch('time.time',return_value=1797534903);p.start();print(m.SCORING_VERSION,m.score_token(d['token'],d.get('dexscreener')))"
  ```

- **Regenerar este dossier:** `python 04_Config/scripts/script_113_dossier_builder.py --mint 3gz24FgWqr9cDu76kRBBT9wRTpFmQKdzfVJ88QEApump --chain solana --stdout`
- **Métrica dual de todas las alertas en sombra:** `python 04_Config/scripts/monitor_shadow.py`
- **Dossier:** versión 1.0 · armado 17/12/2026 20:18 UTC · modo live · huella de los datos de entrada (SHA-256 de `inputs` del .json): `6a88ac46559b9808…`
