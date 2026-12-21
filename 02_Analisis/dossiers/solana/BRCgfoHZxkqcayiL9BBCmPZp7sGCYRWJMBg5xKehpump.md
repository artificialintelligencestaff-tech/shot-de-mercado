# Misanthropic (MISANTHROPIC) — dossier

🎴 Memecoin en Solana (lanzada en pump.fun, migrada a pumpswap) · precio $0,0004091 · liquidez $59.005 · mcap $409.065 (al detectar)  
Detectado el 21/12/2026 14:02 UTC por: WS score alto, MCap > $100K, Volumen masivo (score 100, scorer 7.2.1)  
Cómo adquirirlo: Phantom → Jupiter · slippage 5%  
Ventana de la señal: hasta el 23/12/2026 14:02 UTC (< 48 h) · vigente: quedan 48,0 h  
Material educativo y documentación del método. No es asesoría financiera.  

---

## 🛒 1. Cómo adquirir MISANTHROPIC

Estudio de cómo se adquiere MISANTHROPIC, con los datos de su par.

**Ruta en Solana:** Phantom (https://phantom.app) o Solflare (https://solflare.com) → fondear con SOL o USDC → Jupiter (https://jup.ag) · alternativas: Raydium (https://raydium.io), Orca (https://www.orca.so)

La liquidez principal está en **pumpswap**; un agregador como Jupiter enruta la orden hacia ese pool.

Ruta por exchange centralizado: no cotiza en Binance ni en Coinbase (consulta 21/12/2026 14:02 UTC; CoinGecko sin ficha para este contrato).

### 1.1 Estudio de liquidez del par

| Momento | Pool principal | Liquidez (L) | Slippage sugerido | Impacto $100 | Impacto $1.000 | Impacto $10.000 | Orden con prima 1% | Orden con prima 3% |
|---|---|---|---|---|---|---|---|---|
| al detectar · 21/12/2026 14:02 UTC | pumpswap `Dckxsvz…RaHw` | $59.005 | 5% | 0,339% | 3,390% | 33,895% | $295 | $885 |
| consulta 21/12/2026 14:02 UTC | pumpswap `Dckxsvz…RaHw` | $59.005 | 5% | 0,339% | 3,390% | 33,895% | $295 | $885 |

Modelo: pool de producto constante sin comisiones, con la mitad de L del lado cotizado. La prima del precio promedio de ejecución sobre el spot es **2Δ/L**; el tamaño con prima x es **Δ = x·L/2**. Un agregador puede repartir la orden entre pools. Sin L conocida (bonding curve), el monto exacto lo muestra el DEX. Slippage por tramo de L [H, doc 24 §1.2].

### 1.2 Pasos

1. Instalar la wallet: Phantom (https://phantom.app) o Solflare (https://solflare.com)
2. Fondearla con SOL o USDC, comprados en Binance, Coinbase o Kraken y enviados a la dirección de la wallet. Dejar un resto de SOL para las comisiones de red
3. Conectar la wallet a Jupiter (https://jup.ag); la liquidez principal está en pumpswap
4. Pegar el mint y verificar que coincide carácter por carácter: `BRCgfoHZxkqcayiL9BBCmPZp7sGCYRWJMBg5xKehpump`
5. Configurar el slippage: 5% (liquidez $59.005, consulta 21/12/2026 14:02 UTC)
6. Verificar el contrato en Solscan (https://solscan.io/token/BRCgfoHZxkqcayiL9BBCmPZp7sGCYRWJMBg5xKehpump) y el par en DexScreener (https://dexscreener.com/solana/DckxsvzbRf9a1AEWBQ2yBUT24mivSpKeqxSeZPJJRaHw); mint authority / freeze authority: revocada / revocada · holders 6.100 · top-10 8,69% (consulta 21/12/2026 14:02 UTC)
7. Ejecutar el swap
8. Confirmar la transacción en Solscan. Si el token no aparece en la wallet, agregarlo pegando el mint

### 1.3 Verificación previa

- Contrato en Solscan: https://solscan.io/token/BRCgfoHZxkqcayiL9BBCmPZp7sGCYRWJMBg5xKehpump
- Par en DexScreener: https://dexscreener.com/solana/DckxsvzbRf9a1AEWBQ2yBUT24mivSpKeqxSeZPJJRaHw
- Página del lanzamiento (pump.fun): https://pump.fun/coin/BRCgfoHZxkqcayiL9BBCmPZp7sGCYRWJMBg5xKehpump
- Datos para comparar: mint authority / freeze authority: revocada / revocada · holders 6.100 · top-10 8,69% (consulta 21/12/2026 14:02 UTC)
- [P] enlaces de swap con el par precargado: pendientes de verificación manual de Dirección (doc 24 §1.5); hasta entonces, sitio oficial + mint para pegar

---

## 📊 2. Identificación del activo

| Campo | Valor | Fuente / momento |
|---|---|---|
| Nombre / symbol | Misanthropic / MISANTHROPIC | registro de la detección (trending) |
| Mint / contrato | `BRCgfoHZxkqcayiL9BBCmPZp7sGCYRWJMBg5xKehpump` | registro de la detección |
| Chain / DEX / par | Solana / pumpswap / `DckxsvzbRf9a1AEWBQ2yBUT24mivSpKeqxSeZPJJRaHw` | DexScreener, al detectar (6 par(es) en la consulta 21/12/2026 14:02 UTC) |
| Deployer | `ZXezTa6K1KEtbZwodqu6ScPWraVVdu1Y1AjotR5se5p` | RugCheck `creator` |
| Par creado | 20/12/2026 23:27 UTC | DexScreener `pairCreatedAt` |
| Edad del par al detectar / al alertar / ahora | 14,6 h / 14,6 h / 14,6 h | cálculo con `pairCreatedAt` |
| Mint / freeze authority | revocada / revocada | RugCheck y GoPlus, consulta 21/12/2026 14:02 UTC |
| Holders / top-10 | 6.100 / 8,69% | RugCheck `totalHolders` y suma de `topHolders[:10].pct`, consulta 21/12/2026 14:02 UTC |
| Holders efectivos del top-10 | 1,4 | (Σp)² / Σp² sobre el top-10 de RugCheck: 10 = los diez con el mismo peso; 1 = uno concentra todo |
| Liquidez bloqueada | pump_fun_amm 76%; meteoraDlmm 0%; meteoraDlmm 0% | RugCheck `markets[].lp.lpLockedPct`, consulta 21/12/2026 14:02 UTC |
| Etiquetas de RugCheck | ninguna | RugCheck `risks[].name` (texto de la fuente), consulta 21/12/2026 14:02 UTC |
| Links | DexScreener: https://dexscreener.com/solana/DckxsvzbRf9a1AEWBQ2yBUT24mivSpKeqxSeZPJJRaHw · Solscan: https://solscan.io/token/BRCgfoHZxkqcayiL9BBCmPZp7sGCYRWJMBg5xKehpump · pump.fun: https://pump.fun/coin/BRCgfoHZxkqcayiL9BBCmPZp7sGCYRWJMBg5xKehpump · web: https://misanthropicsol.fun · twitter: https://x.com/Misanthropic_X | consulta 21/12/2026 14:02 UTC |

---

## 🧬 3. Naturaleza del activo

- **Tipo:** Memecoin (grupo a: memecoins micro-cap, doc 23) · origen: lanzada en pump.fun, migrada a pumpswap
- **Categoría / narrativa:** n/d (CoinGecko sin ficha para este contrato; sin narrativa en el registro curado)
- **Qué promete / qué representa:** sin descripción publicada (RugCheck `fileMeta.description` (metadata del token), consulta 21/12/2026 14:02 UTC)
- **Historia:**
  - Par creado el 20/12/2026 23:27 UTC (DexScreener `pairCreatedAt`).
  - Detectado el 21/12/2026 14:02 UTC, con el par a 14,6 h de creado: precio $0,0004091, mcap $409.065, liquidez $59.005.
  - Velas de 1 h de GeckoTerminal (16, desde 20/12/2026 23:00 UTC): apertura $0,00006730 · máximo $0,001882 (21/12/2026 11:00 UTC) · mínimo $0,00006730 (20/12/2026 23:00 UTC) · último cierre $0,0004166.
  - En la consulta 21/12/2026 14:02 UTC: precio $0,0004091, liquidez $59.005, FDV $409.065.

---

## 🔬 4. Método científico aplicado

**Score:** suma de componentes de `script_82.score_token`, recortada a 0–100. Registrado con el scorer **7.2.1**; vigente: **7.2.1**. Tabla de componentes: Anexo C del doc 24.

**Datos de entrada** (DexScreener vía script_82, al detectar: 21/12/2026 14:02 UTC):

| Dato | Valor |
|---|---|
| Precio | $0,0004091 |
| Liquidez | $59.005 |
| MCap | $409.065 |
| Volumen 24 h | $3.700.038 |
| Cambio 24 h | +504% |
| Cambio m5 / h1 | +6,6% / +6,3% |
| Volumen m5 / h1 | $3.466 / $56.725 |
| Trades m5 (compras / ventas) | 287 / 123 |
| Edad del par | 14,6 h |
| Score del feed (WS) | 74 |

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
| Score del feed | score WS × 0,3 | WS 74 × 0,3 | +22,2 |
| MCap | ≥ $100K | $409.065 | +15 |
| Volumen 24 h | ≥ $1M | $3.700.038 | +20 |
| Buy pressure m5 | > 60% (par maduro) | 70% | +25 |
| Momentum | m5 > 0 y h1 > 0 (par maduro) | m5 +6,6% · h1 +6,3% | +20 |
| Volumen m5 | > $1K (par maduro) | $3.466 | +10 |
| Liquidez | ≥ $50K | $59.005 | +10 |
| Cambio 24 h | ≥ +50% | +504% | +10 |
| Sobrecompra | cambio 24 h > 500% con liq/mcap ≥ 3% | +504% · liq/mcap 14,4% | +0 |
| **Total** | recortado a 0–100 |  | **100** |

**Recalculado con el scorer vigente 7.2.1** sobre los mismos datos (reloj fijado en 2026-12-21T14:02:41+00:00, sin estado previo): **100** · motivos: WS score alto, MCap > $100K, Volumen masivo, Buy pressure >60%, Momentum corto+medio positivo, Volumen activo m5 (>$1K), Liquidez decente, Pump 24h, SOBRECOMPRA MEDIA (>500%) + liq/mcap=14.4% >=3% (sin penalización).

**Población** (scorer 7.2.1, 02_Analisis/shadow_v4/_accumulated.json): 139 de 48.668 tokens analizados (0,29%) quedan ≥ 56. Con score 100, este activo queda en el percentil 99,9 de esa población.
**Baseline de la primaria:** 10,5% (tasa de la población sin filtro, doc 22 §1.1).

---

## ⏱️ 6. Vigencia estimada

- **Ventana operativa:** < 48 h desde 21/12/2026 14:02 UTC, hasta 23/12/2026 14:02 UTC · vigente: quedan 48,0 h.
- **Aceleración al detectar:** cambio m5 +6,6% · h1 +6,3% · h24 +504% · volumen m5/h1 0,06 · edad del par 14,6 h.
- **Precio de entrada** (alerta): $0,0004091.
- **Consulta 21/12/2026 14:02 UTC:** $0,0004091 (+0,0% vs la entrada).
- **Métrica dual de este activo:** n/d (sin consulta de velas).
- **Duración histórica de eventos similares** (aciertos primarios del legado v7.1, n = 38 de 75 con velas, medianas): máximo +113% · mínimo posterior -99,6% · último precio a 48 h -99,5%.

---

## 📚 7. Fuentes verificables

- **Registro de la detección:** `02_Analisis/alerts/alert_BRCgfoHZxkqcayiL9BBCmPZp7sGCYRWJMBg5xKehpump_2026-12-21_140249.json` · blob `8cfe122b55ec1129dee4f4b53a267617aca72069` · commit pendiente (archivo sin commitear)
- **Archivo de la corrida:** `01_Datos_Crudos/final_detection/detection_2026-12-21_135738.json` · blob `36bc23748009f93155dc08059b3dfa6553a0e0b5` · commit pendiente (archivo sin commitear)
- **Alerta:** `02_Analisis/alerts/_all_alerts.json`, timestamp `2026-12-21_140249`, status `active_tracking`.
- **Consultas:**
  - DexScreener (vía script_82): https://api.dexscreener.com/latest/dex/tokens/BRCgfoHZxkqcayiL9BBCmPZp7sGCYRWJMBg5xKehpump · registro · 21/12/2026 14:02 UTC
  - DexScreener: https://api.dexscreener.com/latest/dex/tokens/BRCgfoHZxkqcayiL9BBCmPZp7sGCYRWJMBg5xKehpump · HTTP 200 · 21/12/2026 14:02 UTC
  - RugCheck: https://api.rugcheck.xyz/v1/tokens/BRCgfoHZxkqcayiL9BBCmPZp7sGCYRWJMBg5xKehpump/report · HTTP 200 · 21/12/2026 14:02 UTC
  - GoPlus: https://api.gopluslabs.io/api/v1/solana/token_security?contract_addresses=BRCgfoHZxkqcayiL9BBCmPZp7sGCYRWJMBg5xKehpump · HTTP 200 · 21/12/2026 14:02 UTC
  - GeckoTerminal (velas 1 h): https://api.geckoterminal.com/api/v2/networks/solana/pools/DckxsvzbRf9a1AEWBQ2yBUT24mivSpKeqxSeZPJJRaHw/ohlcv/hour?limit=1000 · HTTP 200 · 21/12/2026 14:02 UTC
  - CoinGecko (ficha por contrato): https://api.coingecko.com/api/v3/coins/solana/contract/BRCgfoHZxkqcayiL9BBCmPZp7sGCYRWJMBg5xKehpump · HTTP 404 · 21/12/2026 14:02 UTC
  - Binance (data-api): https://data-api.binance.vision/api/v3/exchangeInfo?symbol=MISANTHROPICUSDT · HTTP 400 · 21/12/2026 14:02 UTC
  - Coinbase (API pública): https://api.exchange.coinbase.com/products/MISANTHROPIC-USD · HTTP 404 · 21/12/2026 14:02 UTC
- **Consistencia entre fuentes** (diferencia relativa):
  - Liquidez DexScreener vs RugCheck: $59.005 vs $59.811 → 1,35%
  - Precio DexScreener vs último cierre 1 h de GeckoTerminal: $0,0004091 vs $0,0004166 → 1,80%
- **Auditar el score** (desde la raíz del repo; reloj fijado en el momento de la detección):

  ```bash
  python -c "import json,importlib.util as u;from unittest import mock;s=u.spec_from_file_location('s82','04_Config/scripts/script_82_final_detection.py');m=u.module_from_spec(s);s.loader.exec_module(m);d=json.load(open('02_Analisis/alerts/alert_BRCgfoHZxkqcayiL9BBCmPZp7sGCYRWJMBg5xKehpump_2026-12-21_140249.json',encoding='utf-8'));d=d.get('BRCgfoHZxkqcayiL9BBCmPZp7sGCYRWJMBg5xKehpump',d);p=mock.patch('time.time',return_value=1797861761);p.start();print(m.SCORING_VERSION,m.score_token(d['token'],d.get('dexscreener')))"
  ```

- **Regenerar este dossier:** `python 04_Config/scripts/script_113_dossier_builder.py --mint BRCgfoHZxkqcayiL9BBCmPZp7sGCYRWJMBg5xKehpump --chain solana --stdout`
- **Métrica dual de todas las alertas en sombra:** `python 04_Config/scripts/monitor_shadow.py`
- **Dossier:** versión 1.0 · armado 21/12/2026 14:02 UTC · modo live · huella de los datos de entrada (SHA-256 de `inputs` del .json): `1d9b450800e8f3d4…`
