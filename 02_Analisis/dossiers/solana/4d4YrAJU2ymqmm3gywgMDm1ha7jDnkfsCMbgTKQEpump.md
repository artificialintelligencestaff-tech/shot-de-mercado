# Hamachi (HAMI) — dossier

🎴 Memecoin en Solana (lanzada en pump.fun, migrada a pumpswap) · precio $0,000006145 · liquidez $5.155 · mcap $6.136 (al detectar)  
Detectado el 18/12/2026 08:08 UTC por: WS score alto, MCap bajo, Volumen alto (score 71, scorer 7.2.1+early-0.2)  
Cómo adquirirlo: Phantom → Jupiter · slippage 10%  
Ventana de la señal: hasta el 20/12/2026 08:08 UTC (< 48 h) · vigente: quedan 47,0 h  
Material educativo y documentación del método. No es asesoría financiera.  

---

## 🛒 1. Cómo adquirir HAMI

Estudio de cómo se adquiere HAMI, con los datos de su par.

**Ruta en Solana:** Phantom (https://phantom.app) o Solflare (https://solflare.com) → fondear con SOL o USDC → Jupiter (https://jup.ag) · alternativas: Raydium (https://raydium.io), Orca (https://www.orca.so)

La liquidez principal está en **pumpswap**; un agregador como Jupiter enruta la orden hacia ese pool.

Ruta por exchange centralizado: no cotiza en Binance ni en Coinbase (consulta 18/12/2026 09:08 UTC; CoinGecko sin ficha para este contrato).

### 1.1 Estudio de liquidez del par

| Momento | Pool principal | Liquidez (L) | Slippage sugerido | Impacto $100 | Impacto $1.000 | Impacto $10.000 | Orden con prima 1% | Orden con prima 3% |
|---|---|---|---|---|---|---|---|---|
| al detectar · 18/12/2026 08:08 UTC | pumpswap `4TxJakw…C9Tt` | $5.155 | 10% | 3,880% | 38,797% | 387,965% | $26 | $77 |
| consulta 18/12/2026 09:08 UTC | pumpswap `4TxJakw…C9Tt` | $4.718 | 10% | 4,239% | 42,389% | 423,889% | $24 | $71 |

Modelo: pool de producto constante sin comisiones, con la mitad de L del lado cotizado. La prima del precio promedio de ejecución sobre el spot es **2Δ/L**; el tamaño con prima x es **Δ = x·L/2**. Un agregador puede repartir la orden entre pools. Sin L conocida (bonding curve), el monto exacto lo muestra el DEX. Slippage por tramo de L [H, doc 24 §1.2].

### 1.2 Pasos

1. Instalar la wallet: Phantom (https://phantom.app) o Solflare (https://solflare.com)
2. Fondearla con SOL o USDC, comprados en Binance, Coinbase o Kraken y enviados a la dirección de la wallet. Dejar un resto de SOL para las comisiones de red
3. Conectar la wallet a Jupiter (https://jup.ag); la liquidez principal está en pumpswap
4. Pegar el mint y verificar que coincide carácter por carácter: `4d4YrAJU2ymqmm3gywgMDm1ha7jDnkfsCMbgTKQEpump`
5. Configurar el slippage: 10% (liquidez $4.718, consulta 18/12/2026 09:08 UTC)
6. Verificar el contrato en Solscan (https://solscan.io/token/4d4YrAJU2ymqmm3gywgMDm1ha7jDnkfsCMbgTKQEpump) y el par en DexScreener (https://dexscreener.com/solana/4TxJakwGm7xab5E25wULaCArLL1s4ME4soutWSwFC9Tt); mint authority / freeze authority: revocada / revocada · holders 1.596 · top-10 79,65% (consulta 18/12/2026 09:08 UTC)
7. Ejecutar el swap
8. Confirmar la transacción en Solscan. Si el token no aparece en la wallet, agregarlo pegando el mint

### 1.3 Verificación previa

- Contrato en Solscan: https://solscan.io/token/4d4YrAJU2ymqmm3gywgMDm1ha7jDnkfsCMbgTKQEpump
- Par en DexScreener: https://dexscreener.com/solana/4TxJakwGm7xab5E25wULaCArLL1s4ME4soutWSwFC9Tt
- Página del lanzamiento (pump.fun): https://pump.fun/coin/4d4YrAJU2ymqmm3gywgMDm1ha7jDnkfsCMbgTKQEpump
- Datos para comparar: mint authority / freeze authority: revocada / revocada · holders 1.596 · top-10 79,65% (consulta 18/12/2026 09:08 UTC)
- [P] enlaces de swap con el par precargado: pendientes de verificación manual de Dirección (doc 24 §1.5); hasta entonces, sitio oficial + mint para pegar

---

## 📊 2. Identificación del activo

| Campo | Valor | Fuente / momento |
|---|---|---|
| Nombre / symbol | Hamachi / HAMI | registro de la detección (trending) |
| Mint / contrato | `4d4YrAJU2ymqmm3gywgMDm1ha7jDnkfsCMbgTKQEpump` | registro de la detección |
| Chain / DEX / par | Solana / pumpswap / `4TxJakwGm7xab5E25wULaCArLL1s4ME4soutWSwFC9Tt` | DexScreener, al detectar (30 par(es) en la consulta 18/12/2026 09:08 UTC) |
| Deployer | `GwJoN3YvyQ3e6rEYAFH4CztQohtjLo1tdTPXpoBXvwxu` | RugCheck `creator` |
| Par creado | 18/12/2026 02:21 UTC | DexScreener `pairCreatedAt` |
| Edad del par al detectar / al alertar / ahora | 5,8 h / 5,8 h / 6,8 h | cálculo con `pairCreatedAt` |
| Mint / freeze authority | revocada / revocada | RugCheck y GoPlus, consulta 18/12/2026 09:08 UTC |
| Holders / top-10 | 1.596 / 79,65% | RugCheck `totalHolders` y suma de `topHolders[:10].pct`, consulta 18/12/2026 09:08 UTC |
| Holders efectivos del top-10 | 1,8 | (Σp)² / Σp² sobre el top-10 de RugCheck: 10 = los diez con el mismo peso; 1 = uno concentra todo |
| Liquidez bloqueada | pump_fun_amm 100% | RugCheck `markets[].lp.lpLockedPct`, consulta 18/12/2026 09:08 UTC |
| Etiquetas de RugCheck | «Low Liquidity» | RugCheck `risks[].name` (texto de la fuente), consulta 18/12/2026 09:08 UTC |
| Links | DexScreener: https://dexscreener.com/solana/4TxJakwGm7xab5E25wULaCArLL1s4ME4soutWSwFC9Tt · Solscan: https://solscan.io/token/4d4YrAJU2ymqmm3gywgMDm1ha7jDnkfsCMbgTKQEpump · pump.fun: https://pump.fun/coin/4d4YrAJU2ymqmm3gywgMDm1ha7jDnkfsCMbgTKQEpump · web / Telegram / X: no publicados en DexScreener | consulta 18/12/2026 09:08 UTC |

---

## 🧬 3. Naturaleza del activo

- **Tipo:** Memecoin (grupo a: memecoins micro-cap, doc 23) · origen: lanzada en pump.fun, migrada a pumpswap
- **Categoría / narrativa:** n/d (CoinGecko sin ficha para este contrato; sin narrativa en el registro curado)
- **Qué promete / qué representa:** sin descripción publicada (RugCheck `fileMeta.description` (metadata del token), consulta 18/12/2026 09:08 UTC)
- **Historia:**
  - Par creado el 18/12/2026 02:21 UTC (DexScreener `pairCreatedAt`).
  - Detectado el 18/12/2026 08:08 UTC, con el par a 5,8 h de creado: precio $0,000006145, mcap $6.136, liquidez $5.155.
  - Velas de 1 h de GeckoTerminal (7, desde 18/12/2026 02:00 UTC): apertura $0,00004461 · máximo $0,00008801 (18/12/2026 02:00 UTC) · mínimo $0,000005438 (18/12/2026 08:00 UTC) · último cierre $0,000005438.
  - En la consulta 18/12/2026 09:08 UTC: precio $0,000005427, liquidez $4.718, FDV $5.419.

---

## 🔬 4. Método científico aplicado

**Score:** suma de componentes de `script_82.score_token`, recortada a 0–100. Registrado con el scorer **7.2.1+early-0.2**; vigente: **7.2.1**. Tabla de componentes: Anexo C del doc 24.

**Datos de entrada** (DexScreener vía script_82, al detectar: 18/12/2026 08:08 UTC):

| Dato | Valor |
|---|---|
| Precio | $0,000006145 |
| Liquidez | $5.155 |
| MCap | $6.136 |
| Volumen 24 h | $192.889 |
| Cambio 24 h | -86% |
| Cambio m5 / h1 | +1,1% / -3,7% |
| Volumen m5 / h1 | $474 / $498 |
| Trades m5 (compras / ventas) | 4 / 12 |
| Edad del par | 5,8 h |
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

Desglose no reproducible desde los motivos registrados (suma 68 vs score 71; motivos sin regla: Anticipación (lib_early_signals early-0.2): +3 — volume_acceleration: vol 5 min ×11.4 la tasa horaria → +3; liquidity_inflow: liquidez +1% en 6 min → +0.07): no se publica.

**Recalculado con el scorer vigente 7.2.1** sobre los mismos datos (reloj fijado en 2026-12-18T08:08:01+00:00, sin estado previo): **68** · motivos: WS score alto, MCap bajo, Volumen alto, Volumen acelerado (5m/1h > 50%), Trades acelerados (5m/1h > 50%), Momentum corto positivo, Venta dominante (buy_pressure <40%), Liquidez baja, Dump 24h.

**Población** (scorer 7.2.1, 02_Analisis/shadow_v4/_accumulated.json): 134 de 48.342 tokens analizados (0,28%) quedan ≥ 56. Con score 68, este activo queda en el percentil 99,8 de esa población.
**Baseline de la primaria:** 10,5% (tasa de la población sin filtro, doc 22 §1.1).

---

## ⏱️ 6. Vigencia estimada

- **Ventana operativa:** < 48 h desde 18/12/2026 08:08 UTC, hasta 20/12/2026 08:08 UTC · vigente: quedan 47,0 h.
- **Aceleración al detectar:** cambio m5 +1,1% · h1 -3,7% · h24 -86% · volumen m5/h1 0,95 · edad del par 5,8 h.
- **Precio de entrada** (alerta): $0,000006145.
- **Consulta 18/12/2026 09:08 UTC:** $0,000005427 (-11,7% vs la entrada).
- **Métrica dual de este activo:** n/d (sin consulta de velas).
- **Duración histórica de eventos similares** (aciertos primarios del legado v7.1, n = 38 de 75 con velas, medianas): máximo +113% · mínimo posterior -99,6% · último precio a 48 h -99,5%.

---

## 📚 7. Fuentes verificables

- **Registro de la detección:** `02_Analisis/alerts/alert_4d4YrAJU2ymqmm3gywgMDm1ha7jDnkfsCMbgTKQEpump_2026-12-18_080801.json` · blob `da313b59e069c3c839a1aebab4dab24c5f9d0eab` · commit `0ac31ee` (2026-12-18T08:49:30Z)
- **Alerta:** `02_Analisis/alerts/_all_alerts.json`, timestamp `2026-12-18_080801`, status `active_tracking`.
- **Consultas:**
  - DexScreener (vía script_82): https://api.dexscreener.com/latest/dex/tokens/4d4YrAJU2ymqmm3gywgMDm1ha7jDnkfsCMbgTKQEpump · registro · 18/12/2026 08:08 UTC
  - DexScreener: https://api.dexscreener.com/latest/dex/tokens/4d4YrAJU2ymqmm3gywgMDm1ha7jDnkfsCMbgTKQEpump · HTTP 200 · 18/12/2026 09:08 UTC
  - RugCheck: https://api.rugcheck.xyz/v1/tokens/4d4YrAJU2ymqmm3gywgMDm1ha7jDnkfsCMbgTKQEpump/report · HTTP 200 · 18/12/2026 09:08 UTC
  - GoPlus: https://api.gopluslabs.io/api/v1/solana/token_security?contract_addresses=4d4YrAJU2ymqmm3gywgMDm1ha7jDnkfsCMbgTKQEpump · HTTP 200 · 18/12/2026 09:08 UTC
  - GeckoTerminal (velas 1 h): https://api.geckoterminal.com/api/v2/networks/solana/pools/4TxJakwGm7xab5E25wULaCArLL1s4ME4soutWSwFC9Tt/ohlcv/hour?limit=1000 · HTTP 200 · 18/12/2026 09:08 UTC
  - CoinGecko (ficha por contrato): https://api.coingecko.com/api/v3/coins/solana/contract/4d4YrAJU2ymqmm3gywgMDm1ha7jDnkfsCMbgTKQEpump · HTTP 404 · 18/12/2026 09:08 UTC
  - Binance (data-api): https://data-api.binance.vision/api/v3/exchangeInfo?symbol=HAMIUSDT · HTTP 400 · 18/12/2026 09:08 UTC
  - Coinbase (API pública): https://api.exchange.coinbase.com/products/HAMI-USD · HTTP 404 · 18/12/2026 09:08 UTC
- **Consistencia entre fuentes** (diferencia relativa):
  - Liquidez DexScreener vs RugCheck: $4.718 vs $5.612 → 15,92%
  - Precio DexScreener vs último cierre 1 h de GeckoTerminal: $0,000005427 vs $0,000005438 → 0,20%
- **Auditar el score** (desde la raíz del repo; reloj fijado en el momento de la detección):

  ```bash
  python -c "import json,importlib.util as u;from unittest import mock;s=u.spec_from_file_location('s82','04_Config/scripts/script_82_final_detection.py');m=u.module_from_spec(s);s.loader.exec_module(m);d=json.load(open('02_Analisis/alerts/alert_4d4YrAJU2ymqmm3gywgMDm1ha7jDnkfsCMbgTKQEpump_2026-12-18_080801.json',encoding='utf-8'));d=d.get('4d4YrAJU2ymqmm3gywgMDm1ha7jDnkfsCMbgTKQEpump',d);p=mock.patch('time.time',return_value=1797581281);p.start();print(m.SCORING_VERSION,m.score_token(d['token'],d.get('dexscreener')))"
  ```

- **Regenerar este dossier:** `python 04_Config/scripts/script_113_dossier_builder.py --mint 4d4YrAJU2ymqmm3gywgMDm1ha7jDnkfsCMbgTKQEpump --chain solana --stdout`
- **Métrica dual de todas las alertas en sombra:** `python 04_Config/scripts/monitor_shadow.py`
- **Dossier:** versión 1.0 · armado 18/12/2026 09:08 UTC · modo live · huella de los datos de entrada (SHA-256 de `inputs` del .json): `d9d0a520091b5bf2…`
