# Hearing Rumors (RUMORS) — dossier

🎴 Memecoin en Solana (lanzada en pump.fun, migrada a pumpswap) · precio $0,0002727 · liquidez $39.097 · mcap $272.348 (al detectar)  
Detectado el 09/12/2026 02:21 UTC por: WS score alto, MCap > $100K, Volumen masivo (score 81, scorer 7.2.1)  
Cómo adquirirlo: Phantom → Jupiter · slippage 10%  
Ventana de la señal: hasta el 11/12/2026 02:21 UTC (< 48 h) · vigente: quedan 48,0 h  
Material educativo y documentación del método. No es asesoría financiera.  

---

## 🛒 1. Cómo adquirir RUMORS

Estudio de cómo se adquiere RUMORS, con los datos de su par.

**Ruta en Solana:** Phantom (https://phantom.app) o Solflare (https://solflare.com) → fondear con SOL o USDC → Jupiter (https://jup.ag) · alternativas: Raydium (https://raydium.io), Orca (https://www.orca.so)

La liquidez principal está en **pumpswap**; un agregador como Jupiter enruta la orden hacia ese pool.

Ruta por exchange centralizado: no cotiza en Binance ni en Coinbase (consulta 09/12/2026 02:21 UTC; CoinGecko sin ficha para este contrato).

### 1.1 Estudio de liquidez del par

| Momento | Pool principal | Liquidez (L) | Slippage sugerido | Impacto $100 | Impacto $1.000 | Impacto $10.000 | Orden con prima 1% | Orden con prima 3% |
|---|---|---|---|---|---|---|---|---|
| al detectar · 09/12/2026 02:21 UTC | pumpswap `FktzPPX…X7Gb` | $39.097 | 10% | 0,512% | 5,115% | 51,154% | $195 | $586 |
| consulta 09/12/2026 02:21 UTC | pumpswap `FktzPPX…X7Gb` | $38.922 | 10% | 0,514% | 5,138% | 51,384% | $195 | $584 |

Modelo: pool de producto constante sin comisiones, con la mitad de L del lado cotizado. La prima del precio promedio de ejecución sobre el spot es **2Δ/L**; el tamaño con prima x es **Δ = x·L/2**. Un agregador puede repartir la orden entre pools. Sin L conocida (bonding curve), el monto exacto lo muestra el DEX. Slippage por tramo de L [H, doc 24 §1.2].

### 1.2 Pasos

1. Instalar la wallet: Phantom (https://phantom.app) o Solflare (https://solflare.com)
2. Fondearla con SOL o USDC, comprados en Binance, Coinbase o Kraken y enviados a la dirección de la wallet. Dejar un resto de SOL para las comisiones de red
3. Conectar la wallet a Jupiter (https://jup.ag); la liquidez principal está en pumpswap
4. Pegar el mint y verificar que coincide carácter por carácter: `CV8u678L71xAv21rGRjnaxvXkHsXvsb99w8z1NCNpump`
5. Configurar el slippage: 10% (liquidez $38.922, consulta 09/12/2026 02:21 UTC)
6. Verificar el contrato en Solscan (https://solscan.io/token/CV8u678L71xAv21rGRjnaxvXkHsXvsb99w8z1NCNpump) y el par en DexScreener (https://dexscreener.com/solana/FktzPPXejbQLNhbBQdqJyJbhmwMmcykzzMuLBpk5X7Gb); mint authority / freeze authority: revocada / revocada · holders 7.441 · top-10 24,35% (consulta 09/12/2026 02:21 UTC)
7. Ejecutar el swap
8. Confirmar la transacción en Solscan. Si el token no aparece en la wallet, agregarlo pegando el mint

### 1.3 Verificación previa

- Contrato en Solscan: https://solscan.io/token/CV8u678L71xAv21rGRjnaxvXkHsXvsb99w8z1NCNpump
- Par en DexScreener: https://dexscreener.com/solana/FktzPPXejbQLNhbBQdqJyJbhmwMmcykzzMuLBpk5X7Gb
- Página del lanzamiento (pump.fun): https://pump.fun/coin/CV8u678L71xAv21rGRjnaxvXkHsXvsb99w8z1NCNpump
- Datos para comparar: mint authority / freeze authority: revocada / revocada · holders 7.441 · top-10 24,35% (consulta 09/12/2026 02:21 UTC)
- [P] enlaces de swap con el par precargado: pendientes de verificación manual de Dirección (doc 24 §1.5); hasta entonces, sitio oficial + mint para pegar

---

## 📊 2. Identificación del activo

| Campo | Valor | Fuente / momento |
|---|---|---|
| Nombre / symbol | Hearing Rumors / RUMORS | registro de la detección (trending) |
| Mint / contrato | `CV8u678L71xAv21rGRjnaxvXkHsXvsb99w8z1NCNpump` | registro de la detección |
| Chain / DEX / par | Solana / pumpswap / `FktzPPXejbQLNhbBQdqJyJbhmwMmcykzzMuLBpk5X7Gb` | DexScreener, al detectar (30 par(es) en la consulta 09/12/2026 02:21 UTC) |
| Deployer | `FR8JyXWmjUAf7RatNiVtXc4cUFKfJg79Tb6ZA66B2Npi` | RugCheck `creator` |
| Par creado | 08/12/2026 21:46 UTC | DexScreener `pairCreatedAt` |
| Edad del par al detectar / al alertar / ahora | 4,6 h / 4,6 h / 4,6 h | cálculo con `pairCreatedAt` |
| Mint / freeze authority | revocada / revocada | RugCheck y GoPlus, consulta 09/12/2026 02:21 UTC |
| Holders / top-10 | 7.441 / 24,35% | RugCheck `totalHolders` y suma de `topHolders[:10].pct`, consulta 09/12/2026 02:21 UTC |
| Holders efectivos del top-10 | 6,4 | (Σp)² / Σp² sobre el top-10 de RugCheck: 10 = los diez con el mismo peso; 1 = uno concentra todo |
| Liquidez bloqueada | pump_fun_amm 100%; meteoraDlmm 0%; meteoraDlmm 0%; meteoraDlmm 0% | RugCheck `markets[].lp.lpLockedPct`, consulta 09/12/2026 02:21 UTC |
| Etiquetas de RugCheck | ninguna | RugCheck `risks[].name` (texto de la fuente), consulta 09/12/2026 02:21 UTC |
| Links | DexScreener: https://dexscreener.com/solana/FktzPPXejbQLNhbBQdqJyJbhmwMmcykzzMuLBpk5X7Gb · Solscan: https://solscan.io/token/CV8u678L71xAv21rGRjnaxvXkHsXvsb99w8z1NCNpump · pump.fun: https://pump.fun/coin/CV8u678L71xAv21rGRjnaxvXkHsXvsb99w8z1NCNpump · twitter: https://x.com/esotericpigeon/status/2130418147664752658?a=sLHuK3VBwdu_WtUz0HM&s=20 | consulta 09/12/2026 02:21 UTC |

---

## 🧬 3. Naturaleza del activo

- **Tipo:** Memecoin (grupo a: memecoins micro-cap, doc 23) · origen: lanzada en pump.fun, migrada a pumpswap
- **Categoría / narrativa:** n/d (CoinGecko sin ficha para este contrato; sin narrativa en el registro curado)
- **Qué promete / qué representa:** sin descripción publicada (RugCheck `fileMeta.description` (metadata del token), consulta 09/12/2026 02:21 UTC)
- **Historia:**
  - Par creado el 08/12/2026 21:46 UTC (DexScreener `pairCreatedAt`).
  - Detectado el 09/12/2026 02:21 UTC, con el par a 4,6 h de creado: precio $0,0002727, mcap $272.348, liquidez $39.097.
  - Velas de 1 h de GeckoTerminal (6, desde 08/12/2026 21:00 UTC): apertura $0,00002624 · máximo $0,0003738 (08/12/2026 23:00 UTC) · mínimo $0,00002331 (08/12/2026 21:00 UTC) · último cierre $0,0002693.
  - En la consulta 09/12/2026 02:21 UTC: precio $0,0002703, liquidez $38.922, FDV $269.963.

---

## 🔬 4. Método científico aplicado

**Score:** suma de componentes de `script_82.score_token`, recortada a 0–100. Registrado con el scorer **7.2.1**; vigente: **7.2.1**. Tabla de componentes: Anexo C del doc 24.

**Datos de entrada** (DexScreener vía script_82, al detectar: 09/12/2026 02:21 UTC):

| Dato | Valor |
|---|---|
| Precio | $0,0002727 |
| Liquidez | $39.097 |
| MCap | $272.348 |
| Volumen 24 h | $2.390.208 |
| Cambio 24 h | +888% |
| Cambio m5 / h1 | -0,2% / +26,4% |
| Volumen m5 / h1 | $18.265 / $149.710 |
| Trades m5 (compras / ventas) | 276 / 228 |
| Edad del par | 4,6 h |
| Score del feed (WS) | 72 |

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

Desglose reconstruido desde los motivos registrados; suma 81 = score registrado 81 [V].

| Componente | Condición | Valor observado | Puntos |
|---|---|---|---|
| Score del feed | score WS × 0,3 | WS 72 × 0,3 | +21,7 |
| MCap | ≥ $100K | $272.348 | +15 |
| Volumen 24 h | ≥ $1M | $2.390.208 | +20 |
| Volumen m5 | > $1K (par maduro) | $18.265 | +10 |
| Liquidez | ≥ $20K | $39.097 | +5 |
| Cambio 24 h | ≥ +50% | +888% | +10 |
| Sobrecompra | cambio 24 h > 500% con liq/mcap ≥ 3% | +888% · liq/mcap 14,4% | +0 |
| **Total** | recortado a 0–100 |  | **81** |

**Recalculado con el scorer vigente 7.2.1** sobre los mismos datos (reloj fijado en 2026-12-09T02:21:10+00:00, sin estado previo): **81** · motivos: WS score alto, MCap > $100K, Volumen masivo, Volumen activo m5 (>$1K), Liquidez mínima, Pump 24h, SOBRECOMPRA MEDIA (>500%) + liq/mcap=14.4% >=3% (sin penalización).

**Población** (scorer 7.2.1, 02_Analisis/shadow_v4/_accumulated.json): 123 de 48.077 tokens analizados (0,26%) quedan ≥ 56. Con score 81, este activo queda en el percentil 99,8 de esa población.
**Baseline de la primaria:** 10,5% (tasa de la población sin filtro, doc 22 §1.1).

---

## ⏱️ 6. Vigencia estimada

- **Ventana operativa:** < 48 h desde 09/12/2026 02:21 UTC, hasta 11/12/2026 02:21 UTC · vigente: quedan 48,0 h.
- **Aceleración al detectar:** cambio m5 -0,2% · h1 +26,4% · h24 +888% · volumen m5/h1 0,12 · edad del par 4,6 h.
- **Precio de entrada** (alerta): $0,0002727.
- **Consulta 09/12/2026 02:21 UTC:** $0,0002703 (-0,9% vs la entrada).
- **Métrica dual de este activo:** n/d (sin consulta de velas).
- **Duración histórica de eventos similares** (aciertos primarios del legado v7.1, n = 38 de 75 con velas, medianas): máximo +113% · mínimo posterior -99,6% · último precio a 48 h -99,5%.

---

## 📚 7. Fuentes verificables

- **Registro de la detección:** `02_Analisis/alerts/alert_CV8u678L71xAv21rGRjnaxvXkHsXvsb99w8z1NCNpump_2026-12-09_022121.json` · blob `23cac817884ae5a7daedd1d3c76cc0d2d9ce4964` · commit pendiente (archivo sin commitear)
- **Archivo de la corrida:** `01_Datos_Crudos/final_detection/detection_2026-12-09_021558.json` · blob `59165ce458a726c2cbc3721f34d9a740b083400b` · commit pendiente (archivo sin commitear)
- **Alerta:** `02_Analisis/alerts/_all_alerts.json`, timestamp `2026-12-09_022121`, status `active_tracking`.
- **Consultas:**
  - DexScreener (vía script_82): https://api.dexscreener.com/latest/dex/tokens/CV8u678L71xAv21rGRjnaxvXkHsXvsb99w8z1NCNpump · registro · 09/12/2026 02:21 UTC
  - DexScreener: https://api.dexscreener.com/latest/dex/tokens/CV8u678L71xAv21rGRjnaxvXkHsXvsb99w8z1NCNpump · HTTP 200 · 09/12/2026 02:21 UTC
  - RugCheck: https://api.rugcheck.xyz/v1/tokens/CV8u678L71xAv21rGRjnaxvXkHsXvsb99w8z1NCNpump/report · HTTP 200 · 09/12/2026 02:21 UTC
  - GoPlus: https://api.gopluslabs.io/api/v1/solana/token_security?contract_addresses=CV8u678L71xAv21rGRjnaxvXkHsXvsb99w8z1NCNpump · HTTP 200 · 09/12/2026 02:21 UTC
  - GeckoTerminal (velas 1 h): https://api.geckoterminal.com/api/v2/networks/solana/pools/FktzPPXejbQLNhbBQdqJyJbhmwMmcykzzMuLBpk5X7Gb/ohlcv/hour?limit=1000 · HTTP 200 · 09/12/2026 02:21 UTC
  - CoinGecko (ficha por contrato): https://api.coingecko.com/api/v3/coins/solana/contract/CV8u678L71xAv21rGRjnaxvXkHsXvsb99w8z1NCNpump · HTTP 404 · 09/12/2026 02:21 UTC
  - Binance (data-api): https://data-api.binance.vision/api/v3/exchangeInfo?symbol=RUMORSUSDT · HTTP 400 · 09/12/2026 02:21 UTC
  - Coinbase (API pública): https://api.exchange.coinbase.com/products/RUMORS-USD · HTTP 404 · 09/12/2026 02:21 UTC
- **Consistencia entre fuentes** (diferencia relativa):
  - Liquidez DexScreener vs RugCheck: $38.922 vs $61.470 → 36,68%
  - Precio DexScreener vs último cierre 1 h de GeckoTerminal: $0,0002703 vs $0,0002693 → 0,36%
- **Auditar el score** (desde la raíz del repo; reloj fijado en el momento de la detección):

  ```bash
  python -c "import json,importlib.util as u;from unittest import mock;s=u.spec_from_file_location('s82','04_Config/scripts/script_82_final_detection.py');m=u.module_from_spec(s);s.loader.exec_module(m);d=json.load(open('02_Analisis/alerts/alert_CV8u678L71xAv21rGRjnaxvXkHsXvsb99w8z1NCNpump_2026-12-09_022121.json',encoding='utf-8'));d=d.get('CV8u678L71xAv21rGRjnaxvXkHsXvsb99w8z1NCNpump',d);p=mock.patch('time.time',return_value=1796782870);p.start();print(m.SCORING_VERSION,m.score_token(d['token'],d.get('dexscreener')))"
  ```

- **Regenerar este dossier:** `python 04_Config/scripts/script_113_dossier_builder.py --mint CV8u678L71xAv21rGRjnaxvXkHsXvsb99w8z1NCNpump --chain solana --stdout`
- **Métrica dual de todas las alertas en sombra:** `python 04_Config/scripts/monitor_shadow.py`
- **Dossier:** versión 1.0 · armado 09/12/2026 02:21 UTC · modo live · huella de los datos de entrada (SHA-256 de `inputs` del .json): `6c2032edf73789a9…`
