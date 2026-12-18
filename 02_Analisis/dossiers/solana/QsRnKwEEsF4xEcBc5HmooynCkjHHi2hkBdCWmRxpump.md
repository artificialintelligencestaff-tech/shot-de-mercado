# Return To Memes (RTM) — dossier

🎴 Memecoin en Solana (lanzada en pump.fun, migrada a pumpswap) · precio $0,00005874 · liquidez $15.114 · mcap $58.746 (al detectar)  
Detectado el 18/12/2026 15:54 UTC por: WS score alto, MCap > $50K, Volumen alto (score 76, scorer 7.2.1)  
Cómo adquirirlo: Phantom → Jupiter · slippage 10%  
Ventana de la señal: hasta el 20/12/2026 15:54 UTC (< 48 h) · vigente: quedan 48,0 h  
Material educativo y documentación del método. No es asesoría financiera.  

---

## 🛒 1. Cómo adquirir RTM

Estudio de cómo se adquiere RTM, con los datos de su par.

**Ruta en Solana:** Phantom (https://phantom.app) o Solflare (https://solflare.com) → fondear con SOL o USDC → Jupiter (https://jup.ag) · alternativas: Raydium (https://raydium.io), Orca (https://www.orca.so)

La liquidez principal está en **pumpswap**; un agregador como Jupiter enruta la orden hacia ese pool.

Ruta por exchange centralizado: no cotiza en Binance ni en Coinbase (consulta 18/12/2026 15:54 UTC; CoinGecko sin ficha para este contrato).

### 1.1 Estudio de liquidez del par

| Momento | Pool principal | Liquidez (L) | Slippage sugerido | Impacto $100 | Impacto $1.000 | Impacto $10.000 | Orden con prima 1% | Orden con prima 3% |
|---|---|---|---|---|---|---|---|---|
| al detectar · 18/12/2026 15:54 UTC | pumpswap `CMYPDER…sAzr` | $15.114 | 10% | 1,323% | 13,233% | 132,327% | $76 | $227 |
| consulta 18/12/2026 15:54 UTC | pumpswap `CMYPDER…sAzr` | $15.114 | 10% | 1,323% | 13,233% | 132,327% | $76 | $227 |

Modelo: pool de producto constante sin comisiones, con la mitad de L del lado cotizado. La prima del precio promedio de ejecución sobre el spot es **2Δ/L**; el tamaño con prima x es **Δ = x·L/2**. Un agregador puede repartir la orden entre pools. Sin L conocida (bonding curve), el monto exacto lo muestra el DEX. Slippage por tramo de L [H, doc 24 §1.2].

### 1.2 Pasos

1. Instalar la wallet: Phantom (https://phantom.app) o Solflare (https://solflare.com)
2. Fondearla con SOL o USDC, comprados en Binance, Coinbase o Kraken y enviados a la dirección de la wallet. Dejar un resto de SOL para las comisiones de red
3. Conectar la wallet a Jupiter (https://jup.ag); la liquidez principal está en pumpswap
4. Pegar el mint y verificar que coincide carácter por carácter: `QsRnKwEEsF4xEcBc5HmooynCkjHHi2hkBdCWmRxpump`
5. Configurar el slippage: 10% (liquidez $15.114, consulta 18/12/2026 15:54 UTC)
6. Verificar el contrato en Solscan (https://solscan.io/token/QsRnKwEEsF4xEcBc5HmooynCkjHHi2hkBdCWmRxpump) y el par en DexScreener (https://dexscreener.com/solana/CMYPDERVWcxaBMJ3uvgZaozp1nnC2PkSR5gkisfjsAzr); mint authority / freeze authority: revocada / revocada · holders 11.262 · top-10 36,12% (consulta 18/12/2026 15:54 UTC)
7. Ejecutar el swap
8. Confirmar la transacción en Solscan. Si el token no aparece en la wallet, agregarlo pegando el mint

### 1.3 Verificación previa

- Contrato en Solscan: https://solscan.io/token/QsRnKwEEsF4xEcBc5HmooynCkjHHi2hkBdCWmRxpump
- Par en DexScreener: https://dexscreener.com/solana/CMYPDERVWcxaBMJ3uvgZaozp1nnC2PkSR5gkisfjsAzr
- Página del lanzamiento (pump.fun): https://pump.fun/coin/QsRnKwEEsF4xEcBc5HmooynCkjHHi2hkBdCWmRxpump
- Datos para comparar: mint authority / freeze authority: revocada / revocada · holders 11.262 · top-10 36,12% (consulta 18/12/2026 15:54 UTC)
- [P] enlaces de swap con el par precargado: pendientes de verificación manual de Dirección (doc 24 §1.5); hasta entonces, sitio oficial + mint para pegar

---

## 📊 2. Identificación del activo

| Campo | Valor | Fuente / momento |
|---|---|---|
| Nombre / symbol | Return To Memes / RTM | registro de la detección (trending) |
| Mint / contrato | `QsRnKwEEsF4xEcBc5HmooynCkjHHi2hkBdCWmRxpump` | registro de la detección |
| Chain / DEX / par | Solana / pumpswap / `CMYPDERVWcxaBMJ3uvgZaozp1nnC2PkSR5gkisfjsAzr` | DexScreener, al detectar (30 par(es) en la consulta 18/12/2026 15:54 UTC) |
| Deployer | `HDiYeqaNT8C76HQASRgqK4w3yVuo7nmaThzcEdRdTY9h` | RugCheck `creator` |
| Par creado | 18/12/2026 14:19 UTC | DexScreener `pairCreatedAt` |
| Edad del par al detectar / al alertar / ahora | 94,6 min / 94,9 min / 95,1 min | cálculo con `pairCreatedAt` |
| Mint / freeze authority | revocada / revocada | RugCheck y GoPlus, consulta 18/12/2026 15:54 UTC |
| Holders / top-10 | 11.262 / 36,12% | RugCheck `totalHolders` y suma de `topHolders[:10].pct`, consulta 18/12/2026 15:54 UTC |
| Holders efectivos del top-10 | 5,0 | (Σp)² / Σp² sobre el top-10 de RugCheck: 10 = los diez con el mismo peso; 1 = uno concentra todo |
| Liquidez bloqueada | pump_fun_amm 100%; meteoraDlmm 0%; meteora_damm_v2 0% | RugCheck `markets[].lp.lpLockedPct`, consulta 18/12/2026 15:54 UTC |
| Etiquetas de RugCheck | ninguna | RugCheck `risks[].name` (texto de la fuente), consulta 18/12/2026 15:54 UTC |
| Links | DexScreener: https://dexscreener.com/solana/CMYPDERVWcxaBMJ3uvgZaozp1nnC2PkSR5gkisfjsAzr · Solscan: https://solscan.io/token/QsRnKwEEsF4xEcBc5HmooynCkjHHi2hkBdCWmRxpump · pump.fun: https://pump.fun/coin/QsRnKwEEsF4xEcBc5HmooynCkjHHi2hkBdCWmRxpump · web: https://msgacoin.fun/ · twitter: https://x.com/bonderonchain/status/2133927904329580604 | consulta 18/12/2026 15:54 UTC |

---

## 🧬 3. Naturaleza del activo

- **Tipo:** Memecoin (grupo a: memecoins micro-cap, doc 23) · origen: lanzada en pump.fun, migrada a pumpswap
- **Categoría / narrativa:** n/d (CoinGecko sin ficha para este contrato; sin narrativa en el registro curado)
- **Qué promete / qué representa:** sin descripción publicada (RugCheck `fileMeta.description` (metadata del token), consulta 18/12/2026 15:54 UTC)
- **Historia:**
  - Par creado el 18/12/2026 14:19 UTC (DexScreener `pairCreatedAt`).
  - Detectado el 18/12/2026 15:54 UTC, con el par a 94,6 min de creado: precio $0,00005874, mcap $58.746, liquidez $15.114.
  - Velas de 1 h de GeckoTerminal (2, desde 18/12/2026 14:00 UTC): apertura $0,00002117 · máximo $0,00007992 (18/12/2026 15:00 UTC) · mínimo $0,000008814 (18/12/2026 14:00 UTC) · último cierre $0,00005851.
  - En la consulta 18/12/2026 15:54 UTC: precio $0,00005874, liquidez $15.114, FDV $58.746.

---

## 🔬 4. Método científico aplicado

**Score:** suma de componentes de `script_82.score_token`, recortada a 0–100. Registrado con el scorer **7.2.1**; vigente: **7.2.1**. Tabla de componentes: Anexo C del doc 24.

**Datos de entrada** (DexScreener vía script_82, al detectar: 18/12/2026 15:54 UTC):

| Dato | Valor |
|---|---|
| Precio | $0,00005874 |
| Liquidez | $15.114 |
| MCap | $58.746 |
| Volumen 24 h | $382.261 |
| Cambio 24 h | +169% |
| Cambio m5 / h1 | +11,7% / -16,2% |
| Volumen m5 / h1 | $4.948 / $150.649 |
| Trades m5 (compras / ventas) | 51 / 76 |
| Edad del par | 94,6 min |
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

Desglose reconstruido desde los motivos registrados; suma 76 = score registrado 76 [V].

| Componente | Condición | Valor observado | Puntos |
|---|---|---|---|
| Score del feed | score WS × 0,3 | WS 78 × 0,3 | +23,4 |
| MCap | ≥ $50K | $58.746 | +10 |
| Volumen 24 h | ≥ $100K | $382.261 | +15 |
| Edge temprano | edad < 4 h (par maduro) | edad 94,6 min | +8 |
| Volumen m5 | > $1K (par maduro) | $4.948 | +10 |
| Liquidez | < $20K | $15.114 | +0 |
| Cambio 24 h | ≥ +50% | +169% | +10 |
| **Total** | recortado a 0–100 |  | **76** |

**Recalculado con el scorer vigente 7.2.1** sobre los mismos datos (reloj fijado en 2026-12-18T15:54:12+00:00, sin estado previo): **76** · motivos: WS score alto, MCap > $50K, Volumen alto, Edge temprano (<4h), Volumen activo m5 (>$1K), Liquidez baja, Pump 24h.

**Población** (scorer 7.2.1, 02_Analisis/shadow_v4/_accumulated.json): 135 de 48.364 tokens analizados (0,28%) quedan ≥ 56. Con score 76, este activo queda en el percentil 99,8 de esa población.
**Baseline de la primaria:** 10,5% (tasa de la población sin filtro, doc 22 §1.1).

---

## ⏱️ 6. Vigencia estimada

- **Ventana operativa:** < 48 h desde 18/12/2026 15:54 UTC, hasta 20/12/2026 15:54 UTC · vigente: quedan 48,0 h.
- **Aceleración al detectar:** cambio m5 +11,7% · h1 -16,2% · h24 +169% · volumen m5/h1 0,03 · edad del par 94,6 min.
- **Precio de entrada** (alerta): $0,00005874.
- **Consulta 18/12/2026 15:54 UTC:** $0,00005874 (+0,0% vs la entrada).
- **Métrica dual de este activo:** n/d (sin consulta de velas).
- **Duración histórica de eventos similares** (aciertos primarios del legado v7.1, n = 38 de 75 con velas, medianas): máximo +113% · mínimo posterior -99,6% · último precio a 48 h -99,5%.

---

## 📚 7. Fuentes verificables

- **Registro de la detección:** `02_Analisis/alerts/alert_QsRnKwEEsF4xEcBc5HmooynCkjHHi2hkBdCWmRxpump_2026-12-18_155432.json` · blob `1e21be6b1713a756a3aafe63b6bb842a6a1ce45d` · commit pendiente (archivo sin commitear)
- **Archivo de la corrida:** `01_Datos_Crudos/final_detection/detection_2026-12-18_154904.json` · blob `12c4173de4a73a33821ae84f464f8e6611d13856` · commit pendiente (archivo sin commitear)
- **Alerta:** `02_Analisis/alerts/_all_alerts.json`, timestamp `2026-12-18_155432`, status `active_tracking`.
- **Consultas:**
  - DexScreener (vía script_82): https://api.dexscreener.com/latest/dex/tokens/QsRnKwEEsF4xEcBc5HmooynCkjHHi2hkBdCWmRxpump · registro · 18/12/2026 15:54 UTC
  - DexScreener: https://api.dexscreener.com/latest/dex/tokens/QsRnKwEEsF4xEcBc5HmooynCkjHHi2hkBdCWmRxpump · HTTP 200 · 18/12/2026 15:54 UTC
  - RugCheck: https://api.rugcheck.xyz/v1/tokens/QsRnKwEEsF4xEcBc5HmooynCkjHHi2hkBdCWmRxpump/report · HTTP 200 · 18/12/2026 15:54 UTC
  - GoPlus: https://api.gopluslabs.io/api/v1/solana/token_security?contract_addresses=QsRnKwEEsF4xEcBc5HmooynCkjHHi2hkBdCWmRxpump · HTTP 200 · 18/12/2026 15:54 UTC
  - GeckoTerminal (velas 1 h): https://api.geckoterminal.com/api/v2/networks/solana/pools/CMYPDERVWcxaBMJ3uvgZaozp1nnC2PkSR5gkisfjsAzr/ohlcv/hour?limit=1000 · HTTP 200 · 18/12/2026 15:54 UTC
  - CoinGecko (ficha por contrato): https://api.coingecko.com/api/v3/coins/solana/contract/QsRnKwEEsF4xEcBc5HmooynCkjHHi2hkBdCWmRxpump · HTTP 404 · 18/12/2026 15:54 UTC
  - Binance (data-api): https://data-api.binance.vision/api/v3/exchangeInfo?symbol=RTMUSDT · HTTP 400 · 18/12/2026 15:54 UTC
  - Coinbase (API pública): https://api.exchange.coinbase.com/products/RTM-USD · HTTP 404 · 18/12/2026 15:54 UTC
- **Consistencia entre fuentes** (diferencia relativa):
  - Liquidez DexScreener vs RugCheck: $15.114 vs $15.097 → 0,11%
  - Precio DexScreener vs último cierre 1 h de GeckoTerminal: $0,00005874 vs $0,00005851 → 0,39%
- **Auditar el score** (desde la raíz del repo; reloj fijado en el momento de la detección):

  ```bash
  python -c "import json,importlib.util as u;from unittest import mock;s=u.spec_from_file_location('s82','04_Config/scripts/script_82_final_detection.py');m=u.module_from_spec(s);s.loader.exec_module(m);d=json.load(open('02_Analisis/alerts/alert_QsRnKwEEsF4xEcBc5HmooynCkjHHi2hkBdCWmRxpump_2026-12-18_155432.json',encoding='utf-8'));d=d.get('QsRnKwEEsF4xEcBc5HmooynCkjHHi2hkBdCWmRxpump',d);p=mock.patch('time.time',return_value=1797609252);p.start();print(m.SCORING_VERSION,m.score_token(d['token'],d.get('dexscreener')))"
  ```

- **Regenerar este dossier:** `python 04_Config/scripts/script_113_dossier_builder.py --mint QsRnKwEEsF4xEcBc5HmooynCkjHHi2hkBdCWmRxpump --chain solana --stdout`
- **Métrica dual de todas las alertas en sombra:** `python 04_Config/scripts/monitor_shadow.py`
- **Dossier:** versión 1.0 · armado 18/12/2026 15:54 UTC · modo live · huella de los datos de entrada (SHA-256 de `inputs` del .json): `1def73621274b331…`
