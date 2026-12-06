# Quantum Stonk (QUANTONK) — dossier

🎴 Memecoin en Solana (lanzada en pump.fun, migrada a pumpswap) · precio $0,00009206 · liquidez $19.638 · mcap $92.064 (al detectar)  
Detectado el 06/12/2026 08:45 UTC por: WS score muy alto, MCap > $50K, Volumen alto (score 99, scorer 7.2.1+early-0.2)  
Cómo adquirirlo: Phantom → Jupiter · slippage 10%  
Ventana de la señal: hasta el 08/12/2026 08:45 UTC (< 48 h) · vigente: quedan 39,2 h  
Material educativo y documentación del método. No es asesoría financiera.  

---

## 🛒 1. Cómo adquirir QUANTONK

Estudio de cómo se adquiere QUANTONK, con los datos de su par.

**Ruta en Solana:** Phantom (https://phantom.app) o Solflare (https://solflare.com) → fondear con SOL o USDC → Jupiter (https://jup.ag) · alternativas: Raydium (https://raydium.io), Orca (https://www.orca.so)

La liquidez principal está en **pumpswap**; un agregador como Jupiter enruta la orden hacia ese pool.

Ruta por exchange centralizado: no cotiza en Binance ni en Coinbase (consulta 06/12/2026 17:32 UTC; CoinGecko sin ficha para este contrato).

### 1.1 Estudio de liquidez del par

| Momento | Pool principal | Liquidez (L) | Slippage sugerido | Impacto $100 | Impacto $1.000 | Impacto $10.000 | Orden con prima 1% | Orden con prima 3% |
|---|---|---|---|---|---|---|---|---|
| al detectar · 06/12/2026 08:45 UTC | pumpswap `GYkK5N1…F56m` | $19.638 | 10% | 1,018% | 10,184% | 101,842% | $98 | $295 |
| consulta 06/12/2026 17:32 UTC | pumpswap `GYkK5N1…F56m` | $1.502 | 10% | 13,316% | 133,158% | 1.331,585% | $8 | $23 |

Modelo: pool de producto constante sin comisiones, con la mitad de L del lado cotizado. La prima del precio promedio de ejecución sobre el spot es **2Δ/L**; el tamaño con prima x es **Δ = x·L/2**. Un agregador puede repartir la orden entre pools. Sin L conocida (bonding curve), el monto exacto lo muestra el DEX. Slippage por tramo de L [H, doc 24 §1.2].

### 1.2 Pasos

1. Instalar la wallet: Phantom (https://phantom.app) o Solflare (https://solflare.com)
2. Fondearla con SOL o USDC, comprados en Binance, Coinbase o Kraken y enviados a la dirección de la wallet. Dejar un resto de SOL para las comisiones de red
3. Conectar la wallet a Jupiter (https://jup.ag); la liquidez principal está en pumpswap
4. Pegar el mint y verificar que coincide carácter por carácter: `2z2dXiCVk4e6Y7zE7bNZhTBQK66AsUF2SqXqVko9pump`
5. Configurar el slippage: 10% (liquidez $1.502, consulta 06/12/2026 17:32 UTC)
6. Verificar el contrato en Solscan (https://solscan.io/token/2z2dXiCVk4e6Y7zE7bNZhTBQK66AsUF2SqXqVko9pump) y el par en DexScreener (https://dexscreener.com/solana/GYkK5N1CSHVk6QJ5eRVL1D21ScLhXZZdYikPt4iSF56m); mint authority / freeze authority: revocada / revocada · holders 196 · top-10 99,81% (consulta 06/12/2026 17:32 UTC)
7. Ejecutar el swap
8. Confirmar la transacción en Solscan. Si el token no aparece en la wallet, agregarlo pegando el mint

### 1.3 Verificación previa

- Contrato en Solscan: https://solscan.io/token/2z2dXiCVk4e6Y7zE7bNZhTBQK66AsUF2SqXqVko9pump
- Par en DexScreener: https://dexscreener.com/solana/GYkK5N1CSHVk6QJ5eRVL1D21ScLhXZZdYikPt4iSF56m
- Página del lanzamiento (pump.fun): https://pump.fun/coin/2z2dXiCVk4e6Y7zE7bNZhTBQK66AsUF2SqXqVko9pump
- Datos para comparar: mint authority / freeze authority: revocada / revocada · holders 196 · top-10 99,81% (consulta 06/12/2026 17:32 UTC)
- [P] enlaces de swap con el par precargado: pendientes de verificación manual de Dirección (doc 24 §1.5); hasta entonces, sitio oficial + mint para pegar

---

## 📊 2. Identificación del activo

| Campo | Valor | Fuente / momento |
|---|---|---|
| Nombre / symbol | Quantum Stonk / QUANTONK | registro de la detección (trending) |
| Mint / contrato | `2z2dXiCVk4e6Y7zE7bNZhTBQK66AsUF2SqXqVko9pump` | registro de la detección |
| Chain / DEX / par | Solana / pumpswap / `GYkK5N1CSHVk6QJ5eRVL1D21ScLhXZZdYikPt4iSF56m` | DexScreener, al detectar (1 par(es) en la consulta 06/12/2026 17:32 UTC) |
| Deployer | `FPjaxwXXxVg961ryDnMwa7Swxn96EgV6PDqKPjHSyANv` | RugCheck `creator` |
| Par creado | 05/12/2026 15:22 UTC | DexScreener `pairCreatedAt` |
| Edad del par al detectar / al alertar / ahora | 17,4 h / 17,4 h / 26,2 h | cálculo con `pairCreatedAt` |
| Mint / freeze authority | revocada / revocada | RugCheck y GoPlus, consulta 06/12/2026 17:32 UTC |
| Holders / top-10 | 196 / 99,81% | RugCheck `totalHolders` y suma de `topHolders[:10].pct`, consulta 06/12/2026 17:32 UTC |
| Holders efectivos del top-10 | 1,1 | (Σp)² / Σp² sobre el top-10 de RugCheck: 10 = los diez con el mismo peso; 1 = uno concentra todo |
| Liquidez bloqueada | pump_fun_amm 100% | RugCheck `markets[].lp.lpLockedPct`, consulta 06/12/2026 17:32 UTC |
| Etiquetas de RugCheck | «Low Liquidity» | RugCheck `risks[].name` (texto de la fuente), consulta 06/12/2026 17:32 UTC |
| Links | DexScreener: https://dexscreener.com/solana/GYkK5N1CSHVk6QJ5eRVL1D21ScLhXZZdYikPt4iSF56m · Solscan: https://solscan.io/token/2z2dXiCVk4e6Y7zE7bNZhTBQK66AsUF2SqXqVko9pump · pump.fun: https://pump.fun/coin/2z2dXiCVk4e6Y7zE7bNZhTBQK66AsUF2SqXqVko9pump · web: https://www.quantumstonk.lol/ · twitter: https://x.com/QuantumStonkSol | consulta 06/12/2026 17:32 UTC |

---

## 🧬 3. Naturaleza del activo

- **Tipo:** Memecoin (grupo a: memecoins micro-cap, doc 23) · origen: lanzada en pump.fun, migrada a pumpswap
- **Categoría / narrativa:** n/d (CoinGecko sin ficha para este contrato; sin narrativa en el registro curado)
- **Qué promete / qué representa:** sin descripción publicada (RugCheck `fileMeta.description` (metadata del token), consulta 06/12/2026 17:32 UTC)
- **Historia:**
  - Par creado el 05/12/2026 15:22 UTC (DexScreener `pairCreatedAt`).
  - Detectado el 06/12/2026 08:45 UTC, con el par a 17,4 h de creado: precio $0,00009206, mcap $92.064, liquidez $19.638.
  - Velas de 1 h de GeckoTerminal (25, desde 05/12/2026 15:00 UTC): apertura $0,00003062 · máximo $0,0007939 (05/12/2026 19:00 UTC) · mínimo $0,000001246 (06/12/2026 10:00 UTC) · último cierre $0,000001373.
  - En la consulta 06/12/2026 17:32 UTC: precio $0,000001369, liquidez $1.502, FDV $1.369.

---

## 🔬 4. Método científico aplicado

**Score:** suma de componentes de `script_82.score_token`, recortada a 0–100. Registrado con el scorer **7.2.1+early-0.2**; vigente: **7.2.1**. Tabla de componentes: Anexo C del doc 24.

**Datos de entrada** (DexScreener vía script_82, al detectar: 06/12/2026 08:45 UTC):

| Dato | Valor |
|---|---|
| Precio | $0,00009206 |
| Liquidez | $19.638 |
| MCap | $92.064 |
| Volumen 24 h | $768.821 |
| Cambio 24 h | +285% |
| Cambio m5 / h1 | -12,0% / -34,1% |
| Volumen m5 / h1 | $1.413 / $22.602 |
| Trades m5 (compras / ventas) | 45 / 9 |
| Edad del par | 17,4 h |
| Score del feed (WS) | 81 |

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

Desglose no reproducible desde los motivos registrados (suma 94 vs score 99; motivos sin regla: score de detección 99 (script_82, hace 2 min) > re-score 94: vale el de detección (paridad con script_97)): no se publica.

**Recalculado con el scorer vigente 7.2.1** sobre los mismos datos (reloj fijado en 2026-12-06T08:45:57+00:00, sin estado previo): **94** · motivos: WS score muy alto, MCap > $50K, Volumen alto, Buy pressure >60%, Volumen activo m5 (>$1K), Liquidez baja, Pump 24h.

**Población** (scorer 7.2.1, 02_Analisis/shadow_v4/_accumulated.json): 118 de 48.003 tokens analizados (0,25%) quedan ≥ 56. Con score 94, este activo queda en el percentil 99,9 de esa población.
**Baseline de la primaria:** 10,5% (tasa de la población sin filtro, doc 22 §1.1).

---

## ⏱️ 6. Vigencia estimada

- **Ventana operativa:** < 48 h desde 06/12/2026 08:45 UTC, hasta 08/12/2026 08:45 UTC · vigente: quedan 39,2 h.
- **Aceleración al detectar:** cambio m5 -12,0% · h1 -34,1% · h24 +285% · volumen m5/h1 0,06 · edad del par 17,4 h.
- **Precio de entrada** (alerta): $0,00009206.
- **Consulta 06/12/2026 17:32 UTC:** $0,000001369 (-98,5% vs la entrada).
- **Métrica dual de este activo:** n/d (sin consulta de velas).
- **Duración histórica de eventos similares** (aciertos primarios del legado v7.1, n = 38 de 75 con velas, medianas): máximo +113% · mínimo posterior -99,6% · último precio a 48 h -99,5%.

---

## 📚 7. Fuentes verificables

- **Registro de la detección:** `02_Analisis/alerts/alert_2z2dXiCVk4e6Y7zE7bNZhTBQK66AsUF2SqXqVko9pump_2026-12-06_084557.json` · blob `82f6b03d65a5cb8b9e2c7ead81e08bbb4b88c44e` · commit `c510e16` (2026-12-06T17:23:20Z)
- **Archivo de la corrida:** `01_Datos_Crudos/final_detection/detection_2026-12-06_083847.json` · blob `f334c180a8f3d30bdc61eeb3aae6b47879391d1c` · commit `c510e16` (2026-12-06T17:23:20Z)
- **Alerta:** `02_Analisis/alerts/_all_alerts.json`, timestamp `2026-12-06_084557`, status `active_tracking`.
- **Consultas:**
  - DexScreener (vía script_82): https://api.dexscreener.com/latest/dex/tokens/2z2dXiCVk4e6Y7zE7bNZhTBQK66AsUF2SqXqVko9pump · registro · 06/12/2026 08:45 UTC
  - DexScreener: https://api.dexscreener.com/latest/dex/tokens/2z2dXiCVk4e6Y7zE7bNZhTBQK66AsUF2SqXqVko9pump · HTTP 200 · 06/12/2026 17:32 UTC
  - RugCheck: https://api.rugcheck.xyz/v1/tokens/2z2dXiCVk4e6Y7zE7bNZhTBQK66AsUF2SqXqVko9pump/report · HTTP 200 · 06/12/2026 17:32 UTC
  - GoPlus: https://api.gopluslabs.io/api/v1/solana/token_security?contract_addresses=2z2dXiCVk4e6Y7zE7bNZhTBQK66AsUF2SqXqVko9pump · HTTP 200 · 06/12/2026 17:32 UTC
  - GeckoTerminal (velas 1 h): https://api.geckoterminal.com/api/v2/networks/solana/pools/GYkK5N1CSHVk6QJ5eRVL1D21ScLhXZZdYikPt4iSF56m/ohlcv/hour?limit=1000 · HTTP 200 · 06/12/2026 17:32 UTC
  - CoinGecko (ficha por contrato): https://api.coingecko.com/api/v3/coins/solana/contract/2z2dXiCVk4e6Y7zE7bNZhTBQK66AsUF2SqXqVko9pump · HTTP 404 · 06/12/2026 17:32 UTC
  - Binance (data-api): https://data-api.binance.vision/api/v3/exchangeInfo?symbol=QUANTONKUSDT · HTTP 400 · 06/12/2026 17:32 UTC
  - Coinbase (API pública): https://api.exchange.coinbase.com/products/QUANTONK-USD · HTTP 404 · 06/12/2026 17:32 UTC
- **Consistencia entre fuentes** (diferencia relativa):
  - Liquidez DexScreener vs RugCheck: $1.502 vs $1.474 → 1,83%
  - Precio DexScreener vs último cierre 1 h de GeckoTerminal: $0,000001369 vs $0,000001373 → 0,31%
- **Auditar el score** (desde la raíz del repo; reloj fijado en el momento de la detección):

  ```bash
  python -c "import json,importlib.util as u;from unittest import mock;s=u.spec_from_file_location('s82','04_Config/scripts/script_82_final_detection.py');m=u.module_from_spec(s);s.loader.exec_module(m);d=json.load(open('02_Analisis/alerts/alert_2z2dXiCVk4e6Y7zE7bNZhTBQK66AsUF2SqXqVko9pump_2026-12-06_084557.json',encoding='utf-8'));d=d.get('2z2dXiCVk4e6Y7zE7bNZhTBQK66AsUF2SqXqVko9pump',d);p=mock.patch('time.time',return_value=1796546757);p.start();print(m.SCORING_VERSION,m.score_token(d['token'],d.get('dexscreener')))"
  ```

- **Regenerar este dossier:** `python 04_Config/scripts/script_113_dossier_builder.py --mint 2z2dXiCVk4e6Y7zE7bNZhTBQK66AsUF2SqXqVko9pump --chain solana --stdout`
- **Métrica dual de todas las alertas en sombra:** `python 04_Config/scripts/monitor_shadow.py`
- **Dossier:** versión 1.0 · armado 06/12/2026 17:32 UTC · modo live · huella de los datos de entrada (SHA-256 de `inputs` del .json): `81113879d161c7cf…`
