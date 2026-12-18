# Chepe (CHEPE) — dossier

🎴 Memecoin en Solana (lanzada en pump.fun, migrada a pumpswap) · precio $0,00005924 · liquidez $15.490 · mcap $59.135 (al detectar)  
Detectado el 18/12/2026 20:21 UTC por: WS score alto, MCap > $50K, Volumen alto (score 87, scorer 7.2.1)  
Cómo adquirirlo: Phantom → Jupiter · slippage 10%  
Ventana de la señal: hasta el 20/12/2026 20:22 UTC (< 48 h) · vigente: quedan 48,0 h  
Material educativo y documentación del método. No es asesoría financiera.  

---

## 🛒 1. Cómo adquirir CHEPE

Estudio de cómo se adquiere CHEPE, con los datos de su par.

**Ruta en Solana:** Phantom (https://phantom.app) o Solflare (https://solflare.com) → fondear con SOL o USDC → Jupiter (https://jup.ag) · alternativas: Raydium (https://raydium.io), Orca (https://www.orca.so)

La liquidez principal está en **pumpswap**; un agregador como Jupiter enruta la orden hacia ese pool.

Ruta por exchange centralizado: no cotiza en Binance ni en Coinbase (consulta 18/12/2026 20:22 UTC; CoinGecko sin ficha para este contrato).

### 1.1 Estudio de liquidez del par

| Momento | Pool principal | Liquidez (L) | Slippage sugerido | Impacto $100 | Impacto $1.000 | Impacto $10.000 | Orden con prima 1% | Orden con prima 3% |
|---|---|---|---|---|---|---|---|---|
| al detectar · 18/12/2026 20:21 UTC | pumpswap `hLby9hP…ushy` | $15.490 | 10% | 1,291% | 12,912% | 129,116% | $77 | $232 |
| consulta 18/12/2026 20:22 UTC | pumpswap `hLby9hP…ushy` | $15.525 | 10% | 1,288% | 12,882% | 128,821% | $78 | $233 |

Modelo: pool de producto constante sin comisiones, con la mitad de L del lado cotizado. La prima del precio promedio de ejecución sobre el spot es **2Δ/L**; el tamaño con prima x es **Δ = x·L/2**. Un agregador puede repartir la orden entre pools. Sin L conocida (bonding curve), el monto exacto lo muestra el DEX. Slippage por tramo de L [H, doc 24 §1.2].

### 1.2 Pasos

1. Instalar la wallet: Phantom (https://phantom.app) o Solflare (https://solflare.com)
2. Fondearla con SOL o USDC, comprados en Binance, Coinbase o Kraken y enviados a la dirección de la wallet. Dejar un resto de SOL para las comisiones de red
3. Conectar la wallet a Jupiter (https://jup.ag); la liquidez principal está en pumpswap
4. Pegar el mint y verificar que coincide carácter por carácter: `7NUo73wkNEGUsVBgwWHw7imz1SALjvFLS81Cvy8tpump`
5. Configurar el slippage: 10% (liquidez $15.525, consulta 18/12/2026 20:22 UTC)
6. Verificar el contrato en Solscan (https://solscan.io/token/7NUo73wkNEGUsVBgwWHw7imz1SALjvFLS81Cvy8tpump) y el par en DexScreener (https://dexscreener.com/solana/hLby9hPzHjBbWYZQbhnpeJ1yozV1iL7jCX2UvcQushy); mint authority / freeze authority: revocada / revocada · holders 3.002 · top-10 36,96% (consulta 18/12/2026 20:22 UTC)
7. Ejecutar el swap
8. Confirmar la transacción en Solscan. Si el token no aparece en la wallet, agregarlo pegando el mint

### 1.3 Verificación previa

- Contrato en Solscan: https://solscan.io/token/7NUo73wkNEGUsVBgwWHw7imz1SALjvFLS81Cvy8tpump
- Par en DexScreener: https://dexscreener.com/solana/hLby9hPzHjBbWYZQbhnpeJ1yozV1iL7jCX2UvcQushy
- Página del lanzamiento (pump.fun): https://pump.fun/coin/7NUo73wkNEGUsVBgwWHw7imz1SALjvFLS81Cvy8tpump
- Datos para comparar: mint authority / freeze authority: revocada / revocada · holders 3.002 · top-10 36,96% (consulta 18/12/2026 20:22 UTC)
- [P] enlaces de swap con el par precargado: pendientes de verificación manual de Dirección (doc 24 §1.5); hasta entonces, sitio oficial + mint para pegar

---

## 📊 2. Identificación del activo

| Campo | Valor | Fuente / momento |
|---|---|---|
| Nombre / symbol | Chepe / CHEPE | registro de la detección (trending) |
| Mint / contrato | `7NUo73wkNEGUsVBgwWHw7imz1SALjvFLS81Cvy8tpump` | registro de la detección |
| Chain / DEX / par | Solana / pumpswap / `hLby9hPzHjBbWYZQbhnpeJ1yozV1iL7jCX2UvcQushy` | DexScreener, al detectar (13 par(es) en la consulta 18/12/2026 20:22 UTC) |
| Deployer | `F6oPkgd69WDof94My4LExgHRh1GgqcAxW4T1DGB9qyNp` | RugCheck `creator` |
| Par creado | 18/12/2026 16:03 UTC | DexScreener `pairCreatedAt` |
| Edad del par al detectar / al alertar / ahora | 4,3 h / 4,3 h / 4,3 h | cálculo con `pairCreatedAt` |
| Mint / freeze authority | revocada / revocada | RugCheck y GoPlus, consulta 18/12/2026 20:22 UTC |
| Holders / top-10 | 3.002 / 36,96% | RugCheck `totalHolders` y suma de `topHolders[:10].pct`, consulta 18/12/2026 20:22 UTC |
| Holders efectivos del top-10 | 5,2 | (Σp)² / Σp² sobre el top-10 de RugCheck: 10 = los diez con el mismo peso; 1 = uno concentra todo |
| Liquidez bloqueada | pump_fun_amm 100% | RugCheck `markets[].lp.lpLockedPct`, consulta 18/12/2026 20:22 UTC |
| Etiquetas de RugCheck | ninguna | RugCheck `risks[].name` (texto de la fuente), consulta 18/12/2026 20:22 UTC |
| Links | DexScreener: https://dexscreener.com/solana/hLby9hPzHjBbWYZQbhnpeJ1yozV1iL7jCX2UvcQushy · Solscan: https://solscan.io/token/7NUo73wkNEGUsVBgwWHw7imz1SALjvFLS81Cvy8tpump · pump.fun: https://pump.fun/coin/7NUo73wkNEGUsVBgwWHw7imz1SALjvFLS81Cvy8tpump · web: https://warosu.org/biz/image/y78s/IGZTNlLsj/gklbuPg · twitter: https://x.com/CHEPEonS0L | consulta 18/12/2026 20:22 UTC |

---

## 🧬 3. Naturaleza del activo

- **Tipo:** Memecoin (grupo a: memecoins micro-cap, doc 23) · origen: lanzada en pump.fun, migrada a pumpswap
- **Categoría / narrativa:** n/d (CoinGecko sin ficha para este contrato; sin narrativa en el registro curado)
- **Qué promete / qué representa:** sin descripción publicada (RugCheck `fileMeta.description` (metadata del token), consulta 18/12/2026 20:22 UTC)
- **Historia:**
  - Par creado el 18/12/2026 16:03 UTC (DexScreener `pairCreatedAt`).
  - Detectado el 18/12/2026 20:21 UTC, con el par a 4,3 h de creado: precio $0,00005924, mcap $59.135, liquidez $15.490.
  - Velas de 1 h de GeckoTerminal (5, desde 18/12/2026 16:00 UTC): apertura $0,00002307 · máximo $0,00009971 (18/12/2026 16:00 UTC) · mínimo $0,00002019 (18/12/2026 16:00 UTC) · último cierre $0,00006034.
  - En la consulta 18/12/2026 20:22 UTC: precio $0,00005949, liquidez $15.525, FDV $59.380.

---

## 🔬 4. Método científico aplicado

**Score:** suma de componentes de `script_82.score_token`, recortada a 0–100. Registrado con el scorer **7.2.1**; vigente: **7.2.1**. Tabla de componentes: Anexo C del doc 24.

**Datos de entrada** (DexScreener vía script_82, al detectar: 18/12/2026 20:21 UTC):

| Dato | Valor |
|---|---|
| Precio | $0,00005924 |
| Liquidez | $15.490 |
| MCap | $59.135 |
| Volumen 24 h | $434.419 |
| Cambio 24 h | +157% |
| Cambio m5 / h1 | +12,5% / +29,9% |
| Volumen m5 / h1 | $1.195 / $14.173 |
| Trades m5 (compras / ventas) | 31 / 43 |
| Edad del par | 4,3 h |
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

Desglose reconstruido desde los motivos registrados; suma 87 = score registrado 87 [V].

| Componente | Condición | Valor observado | Puntos |
|---|---|---|---|
| Score del feed | score WS × 0,3 | WS 75 × 0,3 | +22,5 |
| MCap | ≥ $50K | $59.135 | +10 |
| Volumen 24 h | ≥ $100K | $434.419 | +15 |
| Momentum | m5 > 0 y h1 > 0 (par maduro) | m5 +12,5% · h1 +29,9% | +20 |
| Volumen m5 | > $1K (par maduro) | $1.195 | +10 |
| Liquidez | < $20K | $15.490 | +0 |
| Cambio 24 h | ≥ +50% | +157% | +10 |
| **Total** | recortado a 0–100 |  | **87** |

**Recalculado con el scorer vigente 7.2.1** sobre los mismos datos (reloj fijado en 2026-12-18T20:21:37+00:00, sin estado previo): **87** · motivos: WS score alto, MCap > $50K, Volumen alto, Momentum corto+medio positivo, Volumen activo m5 (>$1K), Liquidez baja, Pump 24h.

**Población** (scorer 7.2.1, 02_Analisis/shadow_v4/_accumulated.json): 136 de 48.400 tokens analizados (0,28%) quedan ≥ 56. Con score 87, este activo queda en el percentil 99,8 de esa población.
**Baseline de la primaria:** 10,5% (tasa de la población sin filtro, doc 22 §1.1).

---

## ⏱️ 6. Vigencia estimada

- **Ventana operativa:** < 48 h desde 18/12/2026 20:22 UTC, hasta 20/12/2026 20:22 UTC · vigente: quedan 48,0 h.
- **Aceleración al detectar:** cambio m5 +12,5% · h1 +29,9% · h24 +157% · volumen m5/h1 0,08 · edad del par 4,3 h.
- **Precio de entrada** (alerta): $0,00005924.
- **Consulta 18/12/2026 20:22 UTC:** $0,00005949 (+0,4% vs la entrada).
- **Métrica dual de este activo:** n/d (sin consulta de velas).
- **Duración histórica de eventos similares** (aciertos primarios del legado v7.1, n = 38 de 75 con velas, medianas): máximo +113% · mínimo posterior -99,6% · último precio a 48 h -99,5%.

---

## 📚 7. Fuentes verificables

- **Registro de la detección:** `02_Analisis/alerts/alert_7NUo73wkNEGUsVBgwWHw7imz1SALjvFLS81Cvy8tpump_2026-12-18_202207.json` · blob `020678efb9e1d9046976e3acedc5508cbdb40328` · commit pendiente (archivo sin commitear)
- **Archivo de la corrida:** `01_Datos_Crudos/final_detection/detection_2026-12-18_201627.json` · blob `2a975508530a31908fbdfc8955615528f92953d6` · commit pendiente (archivo sin commitear)
- **Alerta:** `02_Analisis/alerts/_all_alerts.json`, timestamp `2026-12-18_202207`, status `active_tracking`.
- **Consultas:**
  - DexScreener (vía script_82): https://api.dexscreener.com/latest/dex/tokens/7NUo73wkNEGUsVBgwWHw7imz1SALjvFLS81Cvy8tpump · registro · 18/12/2026 20:21 UTC
  - DexScreener: https://api.dexscreener.com/latest/dex/tokens/7NUo73wkNEGUsVBgwWHw7imz1SALjvFLS81Cvy8tpump · HTTP 200 · 18/12/2026 20:22 UTC
  - RugCheck: https://api.rugcheck.xyz/v1/tokens/7NUo73wkNEGUsVBgwWHw7imz1SALjvFLS81Cvy8tpump/report · HTTP 200 · 18/12/2026 20:22 UTC
  - GoPlus: https://api.gopluslabs.io/api/v1/solana/token_security?contract_addresses=7NUo73wkNEGUsVBgwWHw7imz1SALjvFLS81Cvy8tpump · HTTP 200 · 18/12/2026 20:22 UTC
  - GeckoTerminal (velas 1 h): https://api.geckoterminal.com/api/v2/networks/solana/pools/hLby9hPzHjBbWYZQbhnpeJ1yozV1iL7jCX2UvcQushy/ohlcv/hour?limit=1000 · HTTP 200 · 18/12/2026 20:22 UTC
  - CoinGecko (ficha por contrato): https://api.coingecko.com/api/v3/coins/solana/contract/7NUo73wkNEGUsVBgwWHw7imz1SALjvFLS81Cvy8tpump · HTTP 404 · 18/12/2026 20:22 UTC
  - Binance (data-api): https://data-api.binance.vision/api/v3/exchangeInfo?symbol=CHEPEUSDT · HTTP 400 · 18/12/2026 20:22 UTC
  - Coinbase (API pública): https://api.exchange.coinbase.com/products/CHEPE-USD · HTTP 404 · 18/12/2026 20:22 UTC
- **Consistencia entre fuentes** (diferencia relativa):
  - Liquidez DexScreener vs RugCheck: $15.525 vs $15.595 → 0,45%
  - Precio DexScreener vs último cierre 1 h de GeckoTerminal: $0,00005949 vs $0,00006034 → 1,41%
- **Auditar el score** (desde la raíz del repo; reloj fijado en el momento de la detección):

  ```bash
  python -c "import json,importlib.util as u;from unittest import mock;s=u.spec_from_file_location('s82','04_Config/scripts/script_82_final_detection.py');m=u.module_from_spec(s);s.loader.exec_module(m);d=json.load(open('02_Analisis/alerts/alert_7NUo73wkNEGUsVBgwWHw7imz1SALjvFLS81Cvy8tpump_2026-12-18_202207.json',encoding='utf-8'));d=d.get('7NUo73wkNEGUsVBgwWHw7imz1SALjvFLS81Cvy8tpump',d);p=mock.patch('time.time',return_value=1797625297);p.start();print(m.SCORING_VERSION,m.score_token(d['token'],d.get('dexscreener')))"
  ```

- **Regenerar este dossier:** `python 04_Config/scripts/script_113_dossier_builder.py --mint 7NUo73wkNEGUsVBgwWHw7imz1SALjvFLS81Cvy8tpump --chain solana --stdout`
- **Métrica dual de todas las alertas en sombra:** `python 04_Config/scripts/monitor_shadow.py`
- **Dossier:** versión 1.0 · armado 18/12/2026 20:22 UTC · modo live · huella de los datos de entrada (SHA-256 de `inputs` del .json): `4df5c055566bc1e8…`
