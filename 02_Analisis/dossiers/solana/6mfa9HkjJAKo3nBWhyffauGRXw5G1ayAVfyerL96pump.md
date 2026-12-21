# Frogboy Memes (FROGBOY) — dossier

🎴 Memecoin en Solana (lanzada en pump.fun, migrada a pumpswap) · precio $0,0003656 · liquidez $42.625 · mcap $365.604 (al detectar)  
Detectado el 20/12/2026 20:49 UTC por: WS score alto, MCap > $100K, Volumen masivo (score 91, scorer 7.2.1+early-0.2)  
Cómo adquirirlo: Phantom → Jupiter · slippage 10%  
Ventana de la señal: hasta el 22/12/2026 20:49 UTC (< 48 h) · vigente: quedan 44,7 h  
Material educativo y documentación del método. No es asesoría financiera.  

---

## 🛒 1. Cómo adquirir FROGBOY

Estudio de cómo se adquiere FROGBOY, con los datos de su par.

**Ruta en Solana:** Phantom (https://phantom.app) o Solflare (https://solflare.com) → fondear con SOL o USDC → Jupiter (https://jup.ag) · alternativas: Raydium (https://raydium.io), Orca (https://www.orca.so)

La liquidez principal está en **pumpswap**; un agregador como Jupiter enruta la orden hacia ese pool.

Ruta por exchange centralizado: no cotiza en Binance ni en Coinbase (consulta 21/12/2026 00:10 UTC; CoinGecko sin ficha para este contrato).

### 1.1 Estudio de liquidez del par

| Momento | Pool principal | Liquidez (L) | Slippage sugerido | Impacto $100 | Impacto $1.000 | Impacto $10.000 | Orden con prima 1% | Orden con prima 3% |
|---|---|---|---|---|---|---|---|---|
| al detectar · 20/12/2026 20:49 UTC | pumpswap `F7pZFpT…2r6n` | $42.625 | 10% | 0,469% | 4,692% | 46,920% | $213 | $639 |
| consulta 21/12/2026 00:10 UTC | pumpswap `F7pZFpT…2r6n` | $31.124 | 10% | 0,643% | 6,426% | 64,259% | $156 | $467 |

Modelo: pool de producto constante sin comisiones, con la mitad de L del lado cotizado. La prima del precio promedio de ejecución sobre el spot es **2Δ/L**; el tamaño con prima x es **Δ = x·L/2**. Un agregador puede repartir la orden entre pools. Sin L conocida (bonding curve), el monto exacto lo muestra el DEX. Slippage por tramo de L [H, doc 24 §1.2].

### 1.2 Pasos

1. Instalar la wallet: Phantom (https://phantom.app) o Solflare (https://solflare.com)
2. Fondearla con SOL o USDC, comprados en Binance, Coinbase o Kraken y enviados a la dirección de la wallet. Dejar un resto de SOL para las comisiones de red
3. Conectar la wallet a Jupiter (https://jup.ag); la liquidez principal está en pumpswap
4. Pegar el mint y verificar que coincide carácter por carácter: `6mfa9HkjJAKo3nBWhyffauGRXw5G1ayAVfyerL96pump`
5. Configurar el slippage: 10% (liquidez $31.124, consulta 21/12/2026 00:10 UTC)
6. Verificar el contrato en Solscan (https://solscan.io/token/6mfa9HkjJAKo3nBWhyffauGRXw5G1ayAVfyerL96pump) y el par en DexScreener (https://dexscreener.com/solana/F7pZFpTwLZRiH98sUHoS1BDLQduDJboNob5WFhpF2r6n); mint authority / freeze authority: revocada / revocada · holders 7.348 · top-10 27,74% (consulta 21/12/2026 00:10 UTC)
7. Ejecutar el swap
8. Confirmar la transacción en Solscan. Si el token no aparece en la wallet, agregarlo pegando el mint

### 1.3 Verificación previa

- Contrato en Solscan: https://solscan.io/token/6mfa9HkjJAKo3nBWhyffauGRXw5G1ayAVfyerL96pump
- Par en DexScreener: https://dexscreener.com/solana/F7pZFpTwLZRiH98sUHoS1BDLQduDJboNob5WFhpF2r6n
- Página del lanzamiento (pump.fun): https://pump.fun/coin/6mfa9HkjJAKo3nBWhyffauGRXw5G1ayAVfyerL96pump
- Datos para comparar: mint authority / freeze authority: revocada / revocada · holders 7.348 · top-10 27,74% (consulta 21/12/2026 00:10 UTC)
- [P] enlaces de swap con el par precargado: pendientes de verificación manual de Dirección (doc 24 §1.5); hasta entonces, sitio oficial + mint para pegar

---

## 📊 2. Identificación del activo

| Campo | Valor | Fuente / momento |
|---|---|---|
| Nombre / symbol | Frogboy Memes / FROGBOY | registro de la detección (trending) |
| Mint / contrato | `6mfa9HkjJAKo3nBWhyffauGRXw5G1ayAVfyerL96pump` | registro de la detección |
| Chain / DEX / par | Solana / pumpswap / `F7pZFpTwLZRiH98sUHoS1BDLQduDJboNob5WFhpF2r6n` | DexScreener, al detectar (30 par(es) en la consulta 21/12/2026 00:10 UTC) |
| Deployer | `EwAkBcmdJXf6RWppwPRDYTkB1DFbzysLzX1EdaZFqZ5g` | RugCheck `creator` |
| Par creado | 20/12/2026 18:27 UTC | DexScreener `pairCreatedAt` |
| Edad del par al detectar / al alertar / ahora | 2,4 h / 2,4 h / 5,7 h | cálculo con `pairCreatedAt` |
| Mint / freeze authority | revocada / revocada | RugCheck y GoPlus, consulta 21/12/2026 00:10 UTC |
| Holders / top-10 | 7.348 / 27,74% | RugCheck `totalHolders` y suma de `topHolders[:10].pct`, consulta 21/12/2026 00:10 UTC |
| Holders efectivos del top-10 | 6,2 | (Σp)² / Σp² sobre el top-10 de RugCheck: 10 = los diez con el mismo peso; 1 = uno concentra todo |
| Liquidez bloqueada | pump_fun_amm 100%; meteoraDlmm 0%; meteoraDlmm 0%; meteoraDlmm 0%; meteoraDlmm 0%; meteoraDlmm 0%; raydium_clmm 0%; meteora_damm_v2 0% | RugCheck `markets[].lp.lpLockedPct`, consulta 21/12/2026 00:10 UTC |
| Etiquetas de RugCheck | ninguna | RugCheck `risks[].name` (texto de la fuente), consulta 21/12/2026 00:10 UTC |
| Links | DexScreener: https://dexscreener.com/solana/F7pZFpTwLZRiH98sUHoS1BDLQduDJboNob5WFhpF2r6n · Solscan: https://solscan.io/token/6mfa9HkjJAKo3nBWhyffauGRXw5G1ayAVfyerL96pump · pump.fun: https://pump.fun/coin/6mfa9HkjJAKo3nBWhyffauGRXw5G1ayAVfyerL96pump · web: https://x.com/frogboymemes?s=11 · twitter: https://x.com/frogboymemes?s=11 | consulta 21/12/2026 00:10 UTC |

---

## 🧬 3. Naturaleza del activo

- **Tipo:** Memecoin (grupo a: memecoins micro-cap, doc 23) · origen: lanzada en pump.fun, migrada a pumpswap
- **Categoría / narrativa:** n/d (CoinGecko sin ficha para este contrato; sin narrativa en el registro curado)
- **Qué promete / qué representa:** sin descripción publicada (RugCheck `fileMeta.description` (metadata del token), consulta 21/12/2026 00:10 UTC)
- **Historia:**
  - Par creado el 20/12/2026 18:27 UTC (DexScreener `pairCreatedAt`).
  - Detectado el 20/12/2026 20:49 UTC, con el par a 2,4 h de creado: precio $0,0003656, mcap $365.604, liquidez $42.625.
  - Velas de 1 h de GeckoTerminal (7, desde 20/12/2026 18:00 UTC): apertura $0,00002571 · máximo $0,0006349 (20/12/2026 20:00 UTC) · mínimo $0,00001189 (20/12/2026 19:00 UTC) · último cierre $0,0001873.
  - En la consulta 21/12/2026 00:10 UTC: precio $0,0001903, liquidez $31.124, FDV $190.392.

---

## 🔬 4. Método científico aplicado

**Score:** suma de componentes de `script_82.score_token`, recortada a 0–100. Registrado con el scorer **7.2.1+early-0.2**; vigente: **7.2.1**. Tabla de componentes: Anexo C del doc 24.

**Datos de entrada** (DexScreener vía script_82, al detectar: 20/12/2026 20:49 UTC):

| Dato | Valor |
|---|---|
| Precio | $0,0003656 |
| Liquidez | $42.625 |
| MCap | $365.604 |
| Volumen 24 h | $1.368.034 |
| Cambio 24 h | +1.309% |
| Cambio m5 / h1 | -4,1% / +286,0% |
| Volumen m5 / h1 | $94.184 / $1.063.667 |
| Trades m5 (compras / ventas) | 1.163 / 1.165 |
| Edad del par | 2,4 h |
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

Desglose reconstruido desde los motivos registrados; suma 91 = score registrado 91 [V].

| Componente | Condición | Valor observado | Puntos |
|---|---|---|---|
| Score del feed | score WS × 0,3 | WS 78 × 0,3 | +23,5 |
| MCap | ≥ $100K | $365.604 | +15 |
| Volumen 24 h | ≥ $1M | $1.368.034 | +20 |
| Edge temprano | edad < 4 h (par maduro) | edad 2,4 h | +8 |
| Volumen m5 | > $1K (par maduro) | $94.184 | +10 |
| Liquidez | ≥ $20K | $42.625 | +5 |
| Cambio 24 h | ≥ +50% | +1.309% | +10 |
| Sobrecompra | cambio 24 h > 500% con liq/mcap ≥ 3% | +1.309% · liq/mcap 11,7% | +0 |
| **Total** | recortado a 0–100 |  | **91** |

**Recalculado con el scorer vigente 7.2.1** sobre los mismos datos (reloj fijado en 2026-12-20T20:49:50+00:00, sin estado previo): **91** · motivos: WS score alto, MCap > $100K, Volumen masivo, Edge temprano (<4h), Volumen activo m5 (>$1K), Liquidez mínima, Pump 24h, SOBRECOMPRA MEDIA (>500%) + liq/mcap=11.7% >=3% (sin penalización).

**Población** (scorer 7.2.1, 02_Analisis/shadow_v4/_accumulated.json): 138 de 48.647 tokens analizados (0,28%) quedan ≥ 56. Con score 91, este activo queda en el percentil 99,8 de esa población.
**Baseline de la primaria:** 10,5% (tasa de la población sin filtro, doc 22 §1.1).

---

## ⏱️ 6. Vigencia estimada

- **Ventana operativa:** < 48 h desde 20/12/2026 20:49 UTC, hasta 22/12/2026 20:49 UTC · vigente: quedan 44,7 h.
- **Aceleración al detectar:** cambio m5 -4,1% · h1 +286,0% · h24 +1.309% · volumen m5/h1 0,09 · edad del par 2,4 h.
- **Precio de entrada** (alerta): $0,0003656.
- **Consulta 21/12/2026 00:10 UTC:** $0,0001903 (-47,9% vs la entrada).
- **Métrica dual de este activo:** n/d (sin consulta de velas).
- **Duración histórica de eventos similares** (aciertos primarios del legado v7.1, n = 38 de 75 con velas, medianas): máximo +113% · mínimo posterior -99,6% · último precio a 48 h -99,5%.

---

## 📚 7. Fuentes verificables

- **Registro de la detección:** `02_Analisis/alerts/alert_6mfa9HkjJAKo3nBWhyffauGRXw5G1ayAVfyerL96pump_2026-12-20_204950.json` · blob `47d08b938d077cb14024a64084df41dcb7ffec78` · commit `cc4bc97` (2026-12-21T00:00:52Z)
- **Archivo de la corrida:** `01_Datos_Crudos/final_detection/detection_2026-12-20_204323.json` · blob `f03783a11b4a344eb8d3d095d330e6003859b3c8` · commit `cc4bc97` (2026-12-21T00:00:52Z)
- **Alerta:** `02_Analisis/alerts/_all_alerts.json`, timestamp `2026-12-20_204950`, status `active_tracking`.
- **Consultas:**
  - DexScreener (vía script_82): https://api.dexscreener.com/latest/dex/tokens/6mfa9HkjJAKo3nBWhyffauGRXw5G1ayAVfyerL96pump · registro · 20/12/2026 20:49 UTC
  - DexScreener: https://api.dexscreener.com/latest/dex/tokens/6mfa9HkjJAKo3nBWhyffauGRXw5G1ayAVfyerL96pump · HTTP 200 · 21/12/2026 00:10 UTC
  - RugCheck: https://api.rugcheck.xyz/v1/tokens/6mfa9HkjJAKo3nBWhyffauGRXw5G1ayAVfyerL96pump/report · HTTP 200 · 21/12/2026 00:10 UTC
  - GoPlus: https://api.gopluslabs.io/api/v1/solana/token_security?contract_addresses=6mfa9HkjJAKo3nBWhyffauGRXw5G1ayAVfyerL96pump · HTTP 200 · 21/12/2026 00:10 UTC
  - GeckoTerminal (velas 1 h): https://api.geckoterminal.com/api/v2/networks/solana/pools/F7pZFpTwLZRiH98sUHoS1BDLQduDJboNob5WFhpF2r6n/ohlcv/hour?limit=1000 · HTTP 200 · 21/12/2026 00:10 UTC
  - CoinGecko (ficha por contrato): https://api.coingecko.com/api/v3/coins/solana/contract/6mfa9HkjJAKo3nBWhyffauGRXw5G1ayAVfyerL96pump · HTTP 404 · 21/12/2026 00:10 UTC
  - Binance (data-api): https://data-api.binance.vision/api/v3/exchangeInfo?symbol=FROGBOYUSDT · HTTP 400 · 21/12/2026 00:10 UTC
  - Coinbase (API pública): https://api.exchange.coinbase.com/products/FROGBOY-USD · HTTP 404 · 21/12/2026 00:10 UTC
- **Consistencia entre fuentes** (diferencia relativa):
  - Liquidez DexScreener vs RugCheck: $31.124 vs $40.631 → 23,40%
  - Precio DexScreener vs último cierre 1 h de GeckoTerminal: $0,0001903 vs $0,0001873 → 1,59%
- **Auditar el score** (desde la raíz del repo; reloj fijado en el momento de la detección):

  ```bash
  python -c "import json,importlib.util as u;from unittest import mock;s=u.spec_from_file_location('s82','04_Config/scripts/script_82_final_detection.py');m=u.module_from_spec(s);s.loader.exec_module(m);d=json.load(open('02_Analisis/alerts/alert_6mfa9HkjJAKo3nBWhyffauGRXw5G1ayAVfyerL96pump_2026-12-20_204950.json',encoding='utf-8'));d=d.get('6mfa9HkjJAKo3nBWhyffauGRXw5G1ayAVfyerL96pump',d);p=mock.patch('time.time',return_value=1797799790);p.start();print(m.SCORING_VERSION,m.score_token(d['token'],d.get('dexscreener')))"
  ```

- **Regenerar este dossier:** `python 04_Config/scripts/script_113_dossier_builder.py --mint 6mfa9HkjJAKo3nBWhyffauGRXw5G1ayAVfyerL96pump --chain solana --stdout`
- **Métrica dual de todas las alertas en sombra:** `python 04_Config/scripts/monitor_shadow.py`
- **Dossier:** versión 1.0 · armado 21/12/2026 00:10 UTC · modo live · huella de los datos de entrada (SHA-256 de `inputs` del .json): `943853ec3e2cbcc7…`
