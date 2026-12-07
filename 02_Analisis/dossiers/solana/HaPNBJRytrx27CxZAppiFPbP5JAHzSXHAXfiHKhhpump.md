# Forever Laura (LAURA) — dossier

🎴 Memecoin en Solana (lanzada en pump.fun, migrada a pumpswap) · precio $0,005282 · liquidez $159.540 · mcap $5.282.132 (al detectar)  
Detectado el 07/12/2026 04:40 UTC por: WS score alto, MCap > $1M, Volumen masivo (score 100, scorer 7.2.1)  
Cómo adquirirlo: Phantom → Jupiter · slippage 5%  
Ventana de la señal: hasta el 09/12/2026 04:40 UTC (< 48 h) · vigente: quedan 48,0 h  
Material educativo y documentación del método. No es asesoría financiera.  

---

## 🛒 1. Cómo adquirir LAURA

Estudio de cómo se adquiere LAURA, con los datos de su par.

**Ruta en Solana:** Phantom (https://phantom.app) o Solflare (https://solflare.com) → fondear con SOL o USDC → Jupiter (https://jup.ag) · alternativas: Raydium (https://raydium.io), Orca (https://www.orca.so)

La liquidez principal está en **pumpswap**; un agregador como Jupiter enruta la orden hacia ese pool.

Ruta por exchange centralizado: no cotiza en Binance ni en Coinbase (consulta 07/12/2026 04:41 UTC; CoinGecko sin ficha para este contrato).

### 1.1 Estudio de liquidez del par

| Momento | Pool principal | Liquidez (L) | Slippage sugerido | Impacto $100 | Impacto $1.000 | Impacto $10.000 | Orden con prima 1% | Orden con prima 3% |
|---|---|---|---|---|---|---|---|---|
| al detectar · 07/12/2026 04:40 UTC | pumpswap `bFFhKc4…PAHN` | $159.540 | 5% | 0,125% | 1,254% | 12,536% | $798 | $2.393 |
| consulta 07/12/2026 04:40 UTC | pumpswap `bFFhKc4…PAHN` | $159.540 | 5% | 0,125% | 1,254% | 12,536% | $798 | $2.393 |

Modelo: pool de producto constante sin comisiones, con la mitad de L del lado cotizado. La prima del precio promedio de ejecución sobre el spot es **2Δ/L**; el tamaño con prima x es **Δ = x·L/2**. Un agregador puede repartir la orden entre pools. Sin L conocida (bonding curve), el monto exacto lo muestra el DEX. Slippage por tramo de L [H, doc 24 §1.2].

### 1.2 Pasos

1. Instalar la wallet: Phantom (https://phantom.app) o Solflare (https://solflare.com)
2. Fondearla con SOL o USDC, comprados en Binance, Coinbase o Kraken y enviados a la dirección de la wallet. Dejar un resto de SOL para las comisiones de red
3. Conectar la wallet a Jupiter (https://jup.ag); la liquidez principal está en pumpswap
4. Pegar el mint y verificar que coincide carácter por carácter: `HaPNBJRytrx27CxZAppiFPbP5JAHzSXHAXfiHKhhpump`
5. Configurar el slippage: 5% (liquidez $159.540, consulta 07/12/2026 04:40 UTC)
6. Verificar el contrato en Solscan (https://solscan.io/token/HaPNBJRytrx27CxZAppiFPbP5JAHzSXHAXfiHKhhpump) y el par en DexScreener (https://dexscreener.com/solana/bFFhKc4dHsiBBzgC4NkGWoWvmTQBJkq2NXTFS73PAHN); mint authority / freeze authority: revocada / revocada · holders 4.245 · top-10 21,01% (consulta 07/12/2026 04:40 UTC)
7. Ejecutar el swap
8. Confirmar la transacción en Solscan. Si el token no aparece en la wallet, agregarlo pegando el mint

### 1.3 Verificación previa

- Contrato en Solscan: https://solscan.io/token/HaPNBJRytrx27CxZAppiFPbP5JAHzSXHAXfiHKhhpump
- Par en DexScreener: https://dexscreener.com/solana/bFFhKc4dHsiBBzgC4NkGWoWvmTQBJkq2NXTFS73PAHN
- Página del lanzamiento (pump.fun): https://pump.fun/coin/HaPNBJRytrx27CxZAppiFPbP5JAHzSXHAXfiHKhhpump
- Datos para comparar: mint authority / freeze authority: revocada / revocada · holders 4.245 · top-10 21,01% (consulta 07/12/2026 04:40 UTC)
- [P] enlaces de swap con el par precargado: pendientes de verificación manual de Dirección (doc 24 §1.5); hasta entonces, sitio oficial + mint para pegar

---

## 📊 2. Identificación del activo

| Campo | Valor | Fuente / momento |
|---|---|---|
| Nombre / symbol | Forever Laura / LAURA | registro de la detección (trending) |
| Mint / contrato | `HaPNBJRytrx27CxZAppiFPbP5JAHzSXHAXfiHKhhpump` | registro de la detección |
| Chain / DEX / par | Solana / pumpswap / `bFFhKc4dHsiBBzgC4NkGWoWvmTQBJkq2NXTFS73PAHN` | DexScreener, al detectar (2 par(es) en la consulta 07/12/2026 04:40 UTC) |
| Deployer | `ZXezTa6K1KEtbZwodqu6ScPWraVVdu1Y1AjotR5se5p` | RugCheck `creator` |
| Par creado | 07/12/2026 00:45 UTC | DexScreener `pairCreatedAt` |
| Edad del par al detectar / al alertar / ahora | 3,9 h / 3,9 h / 3,9 h | cálculo con `pairCreatedAt` |
| Mint / freeze authority | revocada / revocada | RugCheck y GoPlus, consulta 07/12/2026 04:40 UTC |
| Holders / top-10 | 4.245 / 21,01% | RugCheck `totalHolders` y suma de `topHolders[:10].pct`, consulta 07/12/2026 04:40 UTC |
| Holders efectivos del top-10 | 10,0 | (Σp)² / Σp² sobre el top-10 de RugCheck: 10 = los diez con el mismo peso; 1 = uno concentra todo |
| Liquidez bloqueada | pump_fun_amm 100% | RugCheck `markets[].lp.lpLockedPct`, consulta 07/12/2026 04:40 UTC |
| Etiquetas de RugCheck | «High holder correlation» | RugCheck `risks[].name` (texto de la fuente), consulta 07/12/2026 04:40 UTC |
| Links | DexScreener: https://dexscreener.com/solana/bFFhKc4dHsiBBzgC4NkGWoWvmTQBJkq2NXTFS73PAHN · Solscan: https://solscan.io/token/HaPNBJRytrx27CxZAppiFPbP5JAHzSXHAXfiHKhhpump · pump.fun: https://pump.fun/coin/HaPNBJRytrx27CxZAppiFPbP5JAHzSXHAXfiHKhhpump · web: https://foreverlaura.world · twitter: https://x.com/LauraMemeSOL · telegram: https://t.me/laura_agent_portal | consulta 07/12/2026 04:40 UTC |

---

## 🧬 3. Naturaleza del activo

- **Tipo:** Memecoin (grupo a: memecoins micro-cap, doc 23) · origen: lanzada en pump.fun, migrada a pumpswap
- **Categoría / narrativa:** n/d (CoinGecko sin ficha para este contrato; sin narrativa en el registro curado)
- **Qué promete / qué representa:** sin descripción publicada (RugCheck `fileMeta.description` (metadata del token), consulta 07/12/2026 04:40 UTC)
- **Historia:**
  - Par creado el 07/12/2026 00:45 UTC (DexScreener `pairCreatedAt`).
  - Detectado el 07/12/2026 04:40 UTC, con el par a 3,9 h de creado: precio $0,005282, mcap $5.282.132, liquidez $159.540.
  - Velas de 1 h de GeckoTerminal (5, desde 07/12/2026 00:00 UTC): apertura $0,0006578 · máximo $0,006453 (07/12/2026 04:00 UTC) · mínimo $0,00006951 (07/12/2026 00:00 UTC) · último cierre $0,005285.
  - En la consulta 07/12/2026 04:40 UTC: precio $0,005282, liquidez $159.540, FDV $5.282.132.

---

## 🔬 4. Método científico aplicado

**Score:** suma de componentes de `script_82.score_token`, recortada a 0–100. Registrado con el scorer **7.2.1**; vigente: **7.2.1**. Tabla de componentes: Anexo C del doc 24.

**Datos de entrada** (DexScreener vía script_82, al detectar: 07/12/2026 04:40 UTC):

| Dato | Valor |
|---|---|
| Precio | $0,005282 |
| Liquidez | $159.540 |
| MCap | $5.282.132 |
| Volumen 24 h | $2.057.903 |
| Cambio 24 h | +7.446% |
| Cambio m5 / h1 | +5,2% / +14,3% |
| Volumen m5 / h1 | $4.372 / $144.746 |
| Trades m5 (compras / ventas) | 408 / 295 |
| Edad del par | 3,9 h |
| Score del feed (WS) | 76 |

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
| Score del feed | score WS × 0,3 | WS 76 × 0,3 | +22,7 |
| MCap | ≥ $1M | $5.282.132 | +25 |
| Volumen 24 h | ≥ $1M | $2.057.903 | +20 |
| Buy pressure m5 | > 55% (par maduro) | 58% | +15 |
| Momentum | m5 > 0 y h1 > 0 (par maduro) | m5 +5,2% · h1 +14,3% | +20 |
| Edge temprano | edad < 4 h (par maduro) | edad 3,9 h | +8 |
| Volumen m5 | > $1K (par maduro) | $4.372 | +10 |
| Liquidez | ≥ $100K | $159.540 | +15 |
| Cambio 24 h | ≥ +50% | +7.446% | +10 |
| Sobrecompra | cambio 24 h > 5.000% con liq/mcap ≥ 3% | +7.446% · liq/mcap 3,0% | +0 |
| **Total** | recortado a 0–100 |  | **100** |

**Recalculado con el scorer vigente 7.2.1** sobre los mismos datos (reloj fijado en 2026-12-07T04:40:42+00:00, sin estado previo): **100** · motivos: WS score alto, MCap > $1M, Volumen masivo, Buy pressure >55%, Momentum corto+medio positivo, Edge temprano (<4h), Volumen activo m5 (>$1K), Liquidez alta, Pump 24h, SOBRECOMPRA ALTA (>5,000%) + liq/mcap=3.0% >=3% (sin penalización).

**Población** (scorer 7.2.1, 02_Analisis/shadow_v4/_accumulated.json): 120 de 48.028 tokens analizados (0,25%) quedan ≥ 56. Con score 100, este activo queda en el percentil 99,9 de esa población.
**Baseline de la primaria:** 10,5% (tasa de la población sin filtro, doc 22 §1.1).

---

## ⏱️ 6. Vigencia estimada

- **Ventana operativa:** < 48 h desde 07/12/2026 04:40 UTC, hasta 09/12/2026 04:40 UTC · vigente: quedan 48,0 h.
- **Aceleración al detectar:** cambio m5 +5,2% · h1 +14,3% · h24 +7.446% · volumen m5/h1 0,03 · edad del par 3,9 h.
- **Precio de entrada** (alerta): $0,005282.
- **Consulta 07/12/2026 04:40 UTC:** $0,005282 (+0,0% vs la entrada).
- **Métrica dual de este activo:** n/d (sin consulta de velas).
- **Duración histórica de eventos similares** (aciertos primarios del legado v7.1, n = 38 de 75 con velas, medianas): máximo +113% · mínimo posterior -99,6% · último precio a 48 h -99,5%.

---

## 📚 7. Fuentes verificables

- **Registro de la detección:** `02_Analisis/alerts/alert_HaPNBJRytrx27CxZAppiFPbP5JAHzSXHAXfiHKhhpump_2026-12-07_044056.json` · blob `306bdaaf30b3c1e1cb22a7b05893ecbd6d9039c8` · commit pendiente (archivo sin commitear)
- **Archivo de la corrida:** `01_Datos_Crudos/final_detection/detection_2026-12-07_043538.json` · blob `b6a8582fe6ade609f21116e763e472fb0e6dcacd` · commit pendiente (archivo sin commitear)
- **Alerta:** `02_Analisis/alerts/_all_alerts.json`, timestamp `2026-12-07_044056`, status `active_tracking`.
- **Consultas:**
  - DexScreener (vía script_82): https://api.dexscreener.com/latest/dex/tokens/HaPNBJRytrx27CxZAppiFPbP5JAHzSXHAXfiHKhhpump · registro · 07/12/2026 04:40 UTC
  - DexScreener: https://api.dexscreener.com/latest/dex/tokens/HaPNBJRytrx27CxZAppiFPbP5JAHzSXHAXfiHKhhpump · HTTP 200 · 07/12/2026 04:40 UTC
  - RugCheck: https://api.rugcheck.xyz/v1/tokens/HaPNBJRytrx27CxZAppiFPbP5JAHzSXHAXfiHKhhpump/report · HTTP 200 · 07/12/2026 04:40 UTC
  - GoPlus: https://api.gopluslabs.io/api/v1/solana/token_security?contract_addresses=HaPNBJRytrx27CxZAppiFPbP5JAHzSXHAXfiHKhhpump · HTTP 200 · 07/12/2026 04:41 UTC
  - GeckoTerminal (velas 1 h): https://api.geckoterminal.com/api/v2/networks/solana/pools/bFFhKc4dHsiBBzgC4NkGWoWvmTQBJkq2NXTFS73PAHN/ohlcv/hour?limit=1000 · HTTP 200 · 07/12/2026 04:41 UTC
  - CoinGecko (ficha por contrato): https://api.coingecko.com/api/v3/coins/solana/contract/HaPNBJRytrx27CxZAppiFPbP5JAHzSXHAXfiHKhhpump · HTTP 404 · 07/12/2026 04:41 UTC
  - Binance (data-api): https://data-api.binance.vision/api/v3/exchangeInfo?symbol=LAURAUSDT · HTTP 400 · 07/12/2026 04:41 UTC
  - Coinbase (API pública): https://api.exchange.coinbase.com/products/LAURA-USD · HTTP 404 · 07/12/2026 04:41 UTC
- **Consistencia entre fuentes** (diferencia relativa):
  - Liquidez DexScreener vs RugCheck: $159.540 vs $159.554 → 0,01%
  - Precio DexScreener vs último cierre 1 h de GeckoTerminal: $0,005282 vs $0,005285 → 0,06%
- **Auditar el score** (desde la raíz del repo; reloj fijado en el momento de la detección):

  ```bash
  python -c "import json,importlib.util as u;from unittest import mock;s=u.spec_from_file_location('s82','04_Config/scripts/script_82_final_detection.py');m=u.module_from_spec(s);s.loader.exec_module(m);d=json.load(open('02_Analisis/alerts/alert_HaPNBJRytrx27CxZAppiFPbP5JAHzSXHAXfiHKhhpump_2026-12-07_044056.json',encoding='utf-8'));d=d.get('HaPNBJRytrx27CxZAppiFPbP5JAHzSXHAXfiHKhhpump',d);p=mock.patch('time.time',return_value=1796618442);p.start();print(m.SCORING_VERSION,m.score_token(d['token'],d.get('dexscreener')))"
  ```

- **Regenerar este dossier:** `python 04_Config/scripts/script_113_dossier_builder.py --mint HaPNBJRytrx27CxZAppiFPbP5JAHzSXHAXfiHKhhpump --chain solana --stdout`
- **Métrica dual de todas las alertas en sombra:** `python 04_Config/scripts/monitor_shadow.py`
- **Dossier:** versión 1.0 · armado 07/12/2026 04:41 UTC · modo live · huella de los datos de entrada (SHA-256 de `inputs` del .json): `8c3ffc262ddadbf5…`
