# Quantum Troll (QROLL) — dossier

🎴 Memecoin en Solana (lanzada en pump.fun, migrada a pumpswap) · precio $0,0004869 · liquidez $46.670 · mcap $486.785 (al detectar)  
Detectado el 06/12/2026 17:32 UTC por: WS score alto, MCap > $100K, Volumen alto (score 100, scorer 7.2.1)  
Cómo adquirirlo: Phantom → Jupiter · slippage 10%  
Ventana de la señal: hasta el 08/12/2026 17:32 UTC (< 48 h) · vigente: quedan 48,0 h  
Material educativo y documentación del método. No es asesoría financiera.  

---

## 🛒 1. Cómo adquirir QROLL

Estudio de cómo se adquiere QROLL, con los datos de su par.

**Ruta en Solana:** Phantom (https://phantom.app) o Solflare (https://solflare.com) → fondear con SOL o USDC → Jupiter (https://jup.ag) · alternativas: Raydium (https://raydium.io), Orca (https://www.orca.so)

La liquidez principal está en **pumpswap**; un agregador como Jupiter enruta la orden hacia ese pool.

Ruta por exchange centralizado: no cotiza en Binance ni en Coinbase (consulta 06/12/2026 17:33 UTC; CoinGecko sin ficha para este contrato).

### 1.1 Estudio de liquidez del par

| Momento | Pool principal | Liquidez (L) | Slippage sugerido | Impacto $100 | Impacto $1.000 | Impacto $10.000 | Orden con prima 1% | Orden con prima 3% |
|---|---|---|---|---|---|---|---|---|
| al detectar · 06/12/2026 17:32 UTC | pumpswap `44L49U6…1V4P` | $46.670 | 10% | 0,429% | 4,285% | 42,854% | $233 | $700 |
| consulta 06/12/2026 17:33 UTC | pumpswap `44L49U6…1V4P` | $46.425 | 10% | 0,431% | 4,308% | 43,080% | $232 | $696 |

Modelo: pool de producto constante sin comisiones, con la mitad de L del lado cotizado. La prima del precio promedio de ejecución sobre el spot es **2Δ/L**; el tamaño con prima x es **Δ = x·L/2**. Un agregador puede repartir la orden entre pools. Sin L conocida (bonding curve), el monto exacto lo muestra el DEX. Slippage por tramo de L [H, doc 24 §1.2].

### 1.2 Pasos

1. Instalar la wallet: Phantom (https://phantom.app) o Solflare (https://solflare.com)
2. Fondearla con SOL o USDC, comprados en Binance, Coinbase o Kraken y enviados a la dirección de la wallet. Dejar un resto de SOL para las comisiones de red
3. Conectar la wallet a Jupiter (https://jup.ag); la liquidez principal está en pumpswap
4. Pegar el mint y verificar que coincide carácter por carácter: `Acta4Z1rzwyv8ZQxzmqAmjsSGfouJD5Z4EyP1LX8pump`
5. Configurar el slippage: 10% (liquidez $46.425, consulta 06/12/2026 17:33 UTC)
6. Verificar el contrato en Solscan (https://solscan.io/token/Acta4Z1rzwyv8ZQxzmqAmjsSGfouJD5Z4EyP1LX8pump) y el par en DexScreener (https://dexscreener.com/solana/44L49U6GBnBwDG56TmePHC2k4m6gL291hyR3iLfJ1V4P); mint authority / freeze authority: revocada / revocada · holders 7.409 · top-10 7,41% (consulta 06/12/2026 17:33 UTC)
7. Ejecutar el swap
8. Confirmar la transacción en Solscan. Si el token no aparece en la wallet, agregarlo pegando el mint

### 1.3 Verificación previa

- Contrato en Solscan: https://solscan.io/token/Acta4Z1rzwyv8ZQxzmqAmjsSGfouJD5Z4EyP1LX8pump
- Par en DexScreener: https://dexscreener.com/solana/44L49U6GBnBwDG56TmePHC2k4m6gL291hyR3iLfJ1V4P
- Página del lanzamiento (pump.fun): https://pump.fun/coin/Acta4Z1rzwyv8ZQxzmqAmjsSGfouJD5Z4EyP1LX8pump
- Datos para comparar: mint authority / freeze authority: revocada / revocada · holders 7.409 · top-10 7,41% (consulta 06/12/2026 17:33 UTC)
- [P] enlaces de swap con el par precargado: pendientes de verificación manual de Dirección (doc 24 §1.5); hasta entonces, sitio oficial + mint para pegar

---

## 📊 2. Identificación del activo

| Campo | Valor | Fuente / momento |
|---|---|---|
| Nombre / symbol | Quantum Troll / QROLL | registro de la detección (trending) |
| Mint / contrato | `Acta4Z1rzwyv8ZQxzmqAmjsSGfouJD5Z4EyP1LX8pump` | registro de la detección |
| Chain / DEX / par | Solana / pumpswap / `44L49U6GBnBwDG56TmePHC2k4m6gL291hyR3iLfJ1V4P` | DexScreener, al detectar (2 par(es) en la consulta 06/12/2026 17:33 UTC) |
| Deployer | `HNVqDnsrsRW6SAnWeC7qKw5Z58xXW8hGKMAvYa3gJ3op` | RugCheck `creator` |
| Par creado | 06/12/2026 12:26 UTC | DexScreener `pairCreatedAt` |
| Edad del par al detectar / al alertar / ahora | 5,1 h / 5,1 h / 5,1 h | cálculo con `pairCreatedAt` |
| Mint / freeze authority | revocada / revocada | RugCheck y GoPlus, consulta 06/12/2026 17:33 UTC |
| Holders / top-10 | 7.409 / 7,41% | RugCheck `totalHolders` y suma de `topHolders[:10].pct`, consulta 06/12/2026 17:33 UTC |
| Holders efectivos del top-10 | 2,2 | (Σp)² / Σp² sobre el top-10 de RugCheck: 10 = los diez con el mismo peso; 1 = uno concentra todo |
| Liquidez bloqueada | pump_fun_amm 100% | RugCheck `markets[].lp.lpLockedPct`, consulta 06/12/2026 17:33 UTC |
| Etiquetas de RugCheck | ninguna | RugCheck `risks[].name` (texto de la fuente), consulta 06/12/2026 17:33 UTC |
| Links | DexScreener: https://dexscreener.com/solana/44L49U6GBnBwDG56TmePHC2k4m6gL291hyR3iLfJ1V4P · Solscan: https://solscan.io/token/Acta4Z1rzwyv8ZQxzmqAmjsSGfouJD5Z4EyP1LX8pump · pump.fun: https://pump.fun/coin/Acta4Z1rzwyv8ZQxzmqAmjsSGfouJD5Z4EyP1LX8pump · web: https://www.quantumtroll.lol/ · twitter: https://x.com/TheQuantumTroll | consulta 06/12/2026 17:33 UTC |

---

## 🧬 3. Naturaleza del activo

- **Tipo:** Memecoin (grupo a: memecoins micro-cap, doc 23) · origen: lanzada en pump.fun, migrada a pumpswap
- **Categoría / narrativa:** n/d (CoinGecko sin ficha para este contrato; sin narrativa en el registro curado)
- **Qué promete / qué representa:** sin descripción publicada (RugCheck `fileMeta.description` (metadata del token), consulta 06/12/2026 17:33 UTC)
- **Historia:**
  - Par creado el 06/12/2026 12:26 UTC (DexScreener `pairCreatedAt`).
  - Detectado el 06/12/2026 17:32 UTC, con el par a 5,1 h de creado: precio $0,0004869, mcap $486.785, liquidez $46.670.
  - Velas de 1 h de GeckoTerminal (6, desde 06/12/2026 12:00 UTC): apertura $0,00003556 · máximo $0,0009477 (06/12/2026 15:00 UTC) · mínimo $0,00002702 (06/12/2026 12:00 UTC) · último cierre $0,0004982.
  - En la consulta 06/12/2026 17:33 UTC: precio $0,0004819, liquidez $46.425, FDV $481.763.

---

## 🔬 4. Método científico aplicado

**Score:** suma de componentes de `script_82.score_token`, recortada a 0–100. Registrado con el scorer **7.2.1**; vigente: **7.2.1**. Tabla de componentes: Anexo C del doc 24.

**Datos de entrada** (DexScreener vía script_82, al detectar: 06/12/2026 17:32 UTC):

| Dato | Valor |
|---|---|
| Precio | $0,0004869 |
| Liquidez | $46.670 |
| MCap | $486.785 |
| Volumen 24 h | $512.990 |
| Cambio 24 h | +1.692% |
| Cambio m5 / h1 | +5,3% / -17,3% |
| Volumen m5 / h1 | $2.079 / $86.808 |
| Trades m5 (compras / ventas) | 68 / 26 |
| Edad del par | 5,1 h |
| Score del feed (WS) | 77 |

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
| Score del feed | score WS × 0,3 | WS 77 × 0,3 | +23,2 |
| MCap | ≥ $100K | $486.785 | +15 |
| Volumen 24 h | ≥ $100K | $512.990 | +15 |
| Buy pressure m5 | > 60% (par maduro) | 72% | +25 |
| Volumen m5 | > $1K (par maduro) | $2.079 | +10 |
| Liquidez | ≥ $20K | $46.670 | +5 |
| Cambio 24 h | ≥ +50% | +1.692% | +10 |
| Sobrecompra | cambio 24 h > 500% con liq/mcap ≥ 3% | +1.692% · liq/mcap 9,6% | +0 |
| **Total** | recortado a 0–100 |  | **100** |

**Recalculado con el scorer vigente 7.2.1** sobre los mismos datos (reloj fijado en 2026-12-06T17:32:42+00:00, sin estado previo): **100** · motivos: WS score alto, MCap > $100K, Volumen alto, Buy pressure >60%, Volumen activo m5 (>$1K), Liquidez mínima, Pump 24h, SOBRECOMPRA MEDIA (>500%) + liq/mcap=9.6% >=3% (sin penalización).

**Población** (scorer 7.2.1, 02_Analisis/shadow_v4/_accumulated.json): 118 de 48.003 tokens analizados (0,25%) quedan ≥ 56. Con score 100, este activo queda en el percentil 99,9 de esa población.
**Baseline de la primaria:** 10,5% (tasa de la población sin filtro, doc 22 §1.1).

---

## ⏱️ 6. Vigencia estimada

- **Ventana operativa:** < 48 h desde 06/12/2026 17:32 UTC, hasta 08/12/2026 17:32 UTC · vigente: quedan 48,0 h.
- **Aceleración al detectar:** cambio m5 +5,3% · h1 -17,3% · h24 +1.692% · volumen m5/h1 0,02 · edad del par 5,1 h.
- **Precio de entrada** (alerta): $0,0004869.
- **Consulta 06/12/2026 17:33 UTC:** $0,0004819 (-1,0% vs la entrada).
- **Métrica dual de este activo:** n/d (sin consulta de velas).
- **Duración histórica de eventos similares** (aciertos primarios del legado v7.1, n = 38 de 75 con velas, medianas): máximo +113% · mínimo posterior -99,6% · último precio a 48 h -99,5%.

---

## 📚 7. Fuentes verificables

- **Registro de la detección:** `02_Analisis/alerts/alert_Acta4Z1rzwyv8ZQxzmqAmjsSGfouJD5Z4EyP1LX8pump_2026-12-06_173249.json` · blob `ba4d6f6e0a2054759a6850845e8af112e6515022` · commit pendiente (archivo sin commitear)
- **Archivo de la corrida:** `01_Datos_Crudos/final_detection/detection_2026-12-06_172738.json` · blob `581fcf1994adffe0220fea73dfaca56b1057322f` · commit pendiente (archivo sin commitear)
- **Alerta:** `02_Analisis/alerts/_all_alerts.json`, timestamp `2026-12-06_173249`, status `active_tracking`.
- **Consultas:**
  - DexScreener (vía script_82): https://api.dexscreener.com/latest/dex/tokens/Acta4Z1rzwyv8ZQxzmqAmjsSGfouJD5Z4EyP1LX8pump · registro · 06/12/2026 17:32 UTC
  - DexScreener: https://api.dexscreener.com/latest/dex/tokens/Acta4Z1rzwyv8ZQxzmqAmjsSGfouJD5Z4EyP1LX8pump · HTTP 200 · 06/12/2026 17:33 UTC
  - RugCheck: https://api.rugcheck.xyz/v1/tokens/Acta4Z1rzwyv8ZQxzmqAmjsSGfouJD5Z4EyP1LX8pump/report · HTTP 200 · 06/12/2026 17:33 UTC
  - GoPlus: https://api.gopluslabs.io/api/v1/solana/token_security?contract_addresses=Acta4Z1rzwyv8ZQxzmqAmjsSGfouJD5Z4EyP1LX8pump · HTTP 200 · 06/12/2026 17:33 UTC
  - GeckoTerminal (velas 1 h): https://api.geckoterminal.com/api/v2/networks/solana/pools/44L49U6GBnBwDG56TmePHC2k4m6gL291hyR3iLfJ1V4P/ohlcv/hour?limit=1000 · HTTP 200 · 06/12/2026 17:33 UTC
  - CoinGecko (ficha por contrato): https://api.coingecko.com/api/v3/coins/solana/contract/Acta4Z1rzwyv8ZQxzmqAmjsSGfouJD5Z4EyP1LX8pump · HTTP 404 · 06/12/2026 17:33 UTC
  - Binance (data-api): https://data-api.binance.vision/api/v3/exchangeInfo?symbol=QROLLUSDT · HTTP 400 · 06/12/2026 17:33 UTC
  - Coinbase (API pública): https://api.exchange.coinbase.com/products/QROLL-USD · HTTP 404 · 06/12/2026 17:33 UTC
- **Consistencia entre fuentes** (diferencia relativa):
  - Liquidez DexScreener vs RugCheck: $46.425 vs $46.066 → 0,77%
  - Precio DexScreener vs último cierre 1 h de GeckoTerminal: $0,0004819 vs $0,0004982 → 3,27%
- **Auditar el score** (desde la raíz del repo; reloj fijado en el momento de la detección):

  ```bash
  python -c "import json,importlib.util as u;from unittest import mock;s=u.spec_from_file_location('s82','04_Config/scripts/script_82_final_detection.py');m=u.module_from_spec(s);s.loader.exec_module(m);d=json.load(open('02_Analisis/alerts/alert_Acta4Z1rzwyv8ZQxzmqAmjsSGfouJD5Z4EyP1LX8pump_2026-12-06_173249.json',encoding='utf-8'));d=d.get('Acta4Z1rzwyv8ZQxzmqAmjsSGfouJD5Z4EyP1LX8pump',d);p=mock.patch('time.time',return_value=1796578362);p.start();print(m.SCORING_VERSION,m.score_token(d['token'],d.get('dexscreener')))"
  ```

- **Regenerar este dossier:** `python 04_Config/scripts/script_113_dossier_builder.py --mint Acta4Z1rzwyv8ZQxzmqAmjsSGfouJD5Z4EyP1LX8pump --chain solana --stdout`
- **Métrica dual de todas las alertas en sombra:** `python 04_Config/scripts/monitor_shadow.py`
- **Dossier:** versión 1.0 · armado 06/12/2026 17:33 UTC · modo live · huella de los datos de entrada (SHA-256 de `inputs` del .json): `8ff8b19426b3d82c…`
