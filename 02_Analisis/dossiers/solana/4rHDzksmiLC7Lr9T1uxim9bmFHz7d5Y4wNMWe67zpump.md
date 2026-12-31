# mimbo (mimbo) — dossier

🎴 Memecoin en Solana (lanzada en pump.fun, migrada a pumpswap) · precio $0,0001434 · liquidez $27.876 · mcap $139.053 (al detectar)  
Detectado el 31/12/2026 07:03 UTC por: WS score alto, MCap > $100K, Volumen alto (score 60, scorer 7.2.1+early-0.2)  
Cómo adquirirlo: Phantom → Jupiter · slippage 10%  
Ventana de la señal: hasta el 02/01/2027 07:03 UTC (< 48 h) · vigente: quedan 43,9 h  
Material educativo y documentación del método. No es asesoría financiera.  

---

## 🛒 1. Cómo adquirir mimbo

Estudio de cómo se adquiere mimbo, con los datos de su par.

**Ruta en Solana:** Phantom (https://phantom.app) o Solflare (https://solflare.com) → fondear con SOL o USDC → Jupiter (https://jup.ag) · alternativas: Raydium (https://raydium.io), Orca (https://www.orca.so)

La liquidez principal está en **pumpswap**; un agregador como Jupiter enruta la orden hacia ese pool.

Ruta por exchange centralizado: no cotiza en Binance ni en Coinbase (consulta 31/12/2026 11:11 UTC; CoinGecko sin pares de este contrato en esos exchanges).

### 1.1 Estudio de liquidez del par

| Momento | Pool principal | Liquidez (L) | Slippage sugerido | Impacto $100 | Impacto $1.000 | Impacto $10.000 | Orden con prima 1% | Orden con prima 3% |
|---|---|---|---|---|---|---|---|---|
| al detectar · 31/12/2026 07:03 UTC | pumpswap `GFWECnV…ig3D` | $27.876 | 10% | 0,717% | 7,175% | 71,747% | $139 | $418 |
| consulta 31/12/2026 11:11 UTC | pumpswap `GFWECnV…ig3D` | $30.418 | 10% | 0,658% | 6,575% | 65,751% | $152 | $456 |

Modelo: pool de producto constante sin comisiones, con la mitad de L del lado cotizado. La prima del precio promedio de ejecución sobre el spot es **2Δ/L**; el tamaño con prima x es **Δ = x·L/2**. Un agregador puede repartir la orden entre pools. Sin L conocida (bonding curve), el monto exacto lo muestra el DEX. Slippage por tramo de L [H, doc 24 §1.2].

### 1.2 Pasos

1. Instalar la wallet: Phantom (https://phantom.app) o Solflare (https://solflare.com)
2. Fondearla con SOL o USDC, comprados en Binance, Coinbase o Kraken y enviados a la dirección de la wallet. Dejar un resto de SOL para las comisiones de red
3. Conectar la wallet a Jupiter (https://jup.ag); la liquidez principal está en pumpswap
4. Pegar el mint y verificar que coincide carácter por carácter: `4rHDzksmiLC7Lr9T1uxim9bmFHz7d5Y4wNMWe67zpump`
5. Configurar el slippage: 10% (liquidez $30.418, consulta 31/12/2026 11:11 UTC)
6. Verificar el contrato en Solscan (https://solscan.io/token/4rHDzksmiLC7Lr9T1uxim9bmFHz7d5Y4wNMWe67zpump) y el par en DexScreener (https://dexscreener.com/solana/GFWECnVYVhPfZhF5yEvPDPJ18UzKdXxVUqhugBv3ig3D); mint authority / freeze authority: revocada / revocada · holders 4.926 · top-10 30,20% (consulta 31/12/2026 11:11 UTC)
7. Ejecutar el swap
8. Confirmar la transacción en Solscan. Si el token no aparece en la wallet, agregarlo pegando el mint

### 1.3 Verificación previa

- Contrato en Solscan: https://solscan.io/token/4rHDzksmiLC7Lr9T1uxim9bmFHz7d5Y4wNMWe67zpump
- Par en DexScreener: https://dexscreener.com/solana/GFWECnVYVhPfZhF5yEvPDPJ18UzKdXxVUqhugBv3ig3D
- Página del lanzamiento (pump.fun): https://pump.fun/coin/4rHDzksmiLC7Lr9T1uxim9bmFHz7d5Y4wNMWe67zpump
- Datos para comparar: mint authority / freeze authority: revocada / revocada · holders 4.926 · top-10 30,20% (consulta 31/12/2026 11:11 UTC)
- [P] enlaces de swap con el par precargado: pendientes de verificación manual de Dirección (doc 24 §1.5); hasta entonces, sitio oficial + mint para pegar

---

## 📊 2. Identificación del activo

| Campo | Valor | Fuente / momento |
|---|---|---|
| Nombre / symbol | mimbo / mimbo | registro de la detección (trending) |
| Mint / contrato | `4rHDzksmiLC7Lr9T1uxim9bmFHz7d5Y4wNMWe67zpump` | registro de la detección |
| Chain / DEX / par | Solana / pumpswap / `GFWECnVYVhPfZhF5yEvPDPJ18UzKdXxVUqhugBv3ig3D` | DexScreener, al detectar (30 par(es) en la consulta 31/12/2026 11:11 UTC) |
| Deployer | `FsKMxycnGYiYKUdWX5YCbDPSNYbynUwd62reGibm6Ngq` | RugCheck `creator` |
| Par creado | 29/12/2026 20:32 UTC | DexScreener `pairCreatedAt` |
| Edad del par al detectar / al alertar / ahora | 34,5 h / 34,5 h / 38,6 h | cálculo con `pairCreatedAt` |
| Mint / freeze authority | revocada / revocada | RugCheck y GoPlus, consulta 31/12/2026 11:11 UTC |
| Holders / top-10 | 4.926 / 30,20% | RugCheck `totalHolders` y suma de `topHolders[:10].pct`, consulta 31/12/2026 11:11 UTC |
| Holders efectivos del top-10 | 6,3 | (Σp)² / Σp² sobre el top-10 de RugCheck: 10 = los diez con el mismo peso; 1 = uno concentra todo |
| Liquidez bloqueada | pump_fun_amm 100%; meteoraDlmm 0%; meteora_damm_v2 0% | RugCheck `markets[].lp.lpLockedPct`, consulta 31/12/2026 11:11 UTC |
| Etiquetas de RugCheck | ninguna | RugCheck `risks[].name` (texto de la fuente), consulta 31/12/2026 11:11 UTC |
| Links | DexScreener: https://dexscreener.com/solana/GFWECnVYVhPfZhF5yEvPDPJ18UzKdXxVUqhugBv3ig3D · Solscan: https://solscan.io/token/4rHDzksmiLC7Lr9T1uxim9bmFHz7d5Y4wNMWe67zpump · pump.fun: https://pump.fun/coin/4rHDzksmiLC7Lr9T1uxim9bmFHz7d5Y4wNMWe67zpump · web: https://www.mimbolab.com/ · twitter: https://x.com/mimboai | consulta 31/12/2026 11:11 UTC |

---

## 🧬 3. Naturaleza del activo

- **Tipo:** Memecoin (grupo a: memecoins micro-cap, doc 23) · origen: lanzada en pump.fun, migrada a pumpswap
- **Categoría / narrativa:** CoinGecko: Solana Ecosystem, Pump.fun Ecosystem · scanner multi-chain: grupo a (memecoins micro-cap, trending_pools de solana)
- **Qué promete / qué representa:** sin descripción publicada (RugCheck `fileMeta.description` (metadata del token), consulta 31/12/2026 11:11 UTC)
- **Historia:**
  - Par creado el 29/12/2026 20:32 UTC (DexScreener `pairCreatedAt`).
  - Detectado el 31/12/2026 07:03 UTC, con el par a 34,5 h de creado: precio $0,0001434, mcap $139.053, liquidez $27.876.
  - Velas de 1 h de GeckoTerminal (40, desde 29/12/2026 20:00 UTC): apertura $0,00002509 · máximo $0,0002855 (30/12/2026 16:00 UTC) · mínimo $0,00001445 (29/12/2026 20:00 UTC) · último cierre $0,0001692.
  - En la consulta 31/12/2026 11:11 UTC: precio $0,0001695, liquidez $30.418, FDV $164.418.

---

## 🔬 4. Método científico aplicado

**Score:** suma de componentes de `script_82.score_token`, recortada a 0–100. Registrado con el scorer **7.2.1+early-0.2**; vigente: **7.2.1**. Tabla de componentes: Anexo C del doc 24.

**Datos de entrada** (DexScreener vía script_82, al detectar: 31/12/2026 07:03 UTC):

| Dato | Valor |
|---|---|
| Precio | $0,0001434 |
| Liquidez | $27.876 |
| MCap | $139.053 |
| Volumen 24 h | $774.202 |
| Cambio 24 h | +115% |
| Cambio m5 / h1 | +0,6% / +9,2% |
| Volumen m5 / h1 | $261 / $6.745 |
| Trades m5 (compras / ventas) | 7 / 2 |
| Edad del par | 34,5 h |
| Score del feed (WS) | 68 |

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

Desglose reconstruido desde los motivos registrados; suma 60 = score registrado 60 [V].

| Componente | Condición | Valor observado | Puntos |
|---|---|---|---|
| Score del feed | score WS × 0,3 | WS 68 × 0,3 | +20,4 |
| MCap | ≥ $100K | $139.053 | +15 |
| Volumen 24 h | ≥ $100K | $774.202 | +15 |
| Buy pressure m5 | > 60% (par maduro) | 78% | +25 |
| Momentum | m5 > 0 y h1 > 0 (par maduro) | m5 +0,6% · h1 +9,2% | +20 |
| Par viejo | edad > 24 h | edad 34,5 h | -50 |
| Liquidez | ≥ $20K | $27.876 | +5 |
| Cambio 24 h | ≥ +50% | +115% | +10 |
| **Total** | recortado a 0–100 |  | **60** |

**Recalculado con el scorer vigente 7.2.1** sobre los mismos datos (reloj fijado en 2026-12-31T07:03:04+00:00, sin estado previo): **60** · motivos: WS score alto, MCap > $100K, Volumen alto, Buy pressure >60%, Momentum corto+medio positivo, Par >24h, no nativo pump.fun, Liquidez mínima, Pump 24h.

**Población** (scorer 7.2.1, 02_Analisis/shadow_v4/_accumulated.json): 151 de 49.526 tokens analizados (0,30%) quedan ≥ 56. Con score 60, este activo queda en el percentil 99,7 de esa población.
**Baseline de la primaria:** 10,5% (tasa de la población sin filtro, doc 22 §1.1).

---

## ⏱️ 6. Vigencia estimada

- **Ventana operativa:** < 48 h desde 31/12/2026 07:03 UTC, hasta 02/01/2027 07:03 UTC · vigente: quedan 43,9 h.
- **Aceleración al detectar:** cambio m5 +0,6% · h1 +9,2% · h24 +115% · volumen m5/h1 0,04 · edad del par 34,5 h.
- **Precio de entrada** (alerta): $0,0001434.
- **Consulta 31/12/2026 11:11 UTC:** $0,0001695 (+18,2% vs la entrada).
- **Métrica dual de este activo:** n/d (sin consulta de velas).
- **Duración histórica de eventos similares** (aciertos primarios del legado v7.1, n = 38 de 75 con velas, medianas): máximo +113% · mínimo posterior -99,6% · último precio a 48 h -99,5%.

---

## 📚 7. Fuentes verificables

- **Registro de la detección:** `02_Analisis/alerts/alert_4rHDzksmiLC7Lr9T1uxim9bmFHz7d5Y4wNMWe67zpump_2026-12-31_070304.json` · blob `0cd397f0e3e722abc1e6678c9782a73606544c61` · commit `60e2f35` (2026-12-31T10:46:13Z)
- **Alerta:** `02_Analisis/alerts/_all_alerts.json`, timestamp `2026-12-31_070304`, status `active_tracking`.
- **Consultas:**
  - DexScreener (vía script_82): https://api.dexscreener.com/latest/dex/tokens/4rHDzksmiLC7Lr9T1uxim9bmFHz7d5Y4wNMWe67zpump · registro · 31/12/2026 07:03 UTC
  - DexScreener: https://api.dexscreener.com/latest/dex/tokens/4rHDzksmiLC7Lr9T1uxim9bmFHz7d5Y4wNMWe67zpump · HTTP 200 · 31/12/2026 11:11 UTC
  - RugCheck: https://api.rugcheck.xyz/v1/tokens/4rHDzksmiLC7Lr9T1uxim9bmFHz7d5Y4wNMWe67zpump/report · HTTP 200 · 31/12/2026 11:11 UTC
  - GoPlus: https://api.gopluslabs.io/api/v1/solana/token_security?contract_addresses=4rHDzksmiLC7Lr9T1uxim9bmFHz7d5Y4wNMWe67zpump · HTTP 200 · 31/12/2026 11:11 UTC
  - GeckoTerminal (velas 1 h): https://api.geckoterminal.com/api/v2/networks/solana/pools/GFWECnVYVhPfZhF5yEvPDPJ18UzKdXxVUqhugBv3ig3D/ohlcv/hour?limit=1000 · HTTP 200 · 31/12/2026 11:11 UTC
  - CoinGecko (ficha por contrato): https://api.coingecko.com/api/v3/coins/solana/contract/4rHDzksmiLC7Lr9T1uxim9bmFHz7d5Y4wNMWe67zpump · HTTP 200 · 31/12/2026 11:11 UTC
  - Binance (data-api): https://data-api.binance.vision/api/v3/exchangeInfo?symbol=MIMBOUSDT · HTTP 400 · 31/12/2026 11:11 UTC
  - Coinbase (API pública): https://api.exchange.coinbase.com/products/MIMBO-USD · HTTP 404 · 31/12/2026 11:11 UTC
- **Consistencia entre fuentes** (diferencia relativa):
  - Liquidez DexScreener vs RugCheck: $30.418 vs $34.987 → 13,06%
  - Precio DexScreener vs último cierre 1 h de GeckoTerminal: $0,0001695 vs $0,0001692 → 0,18%
- **Auditar el score** (desde la raíz del repo; reloj fijado en el momento de la detección):

  ```bash
  python -c "import json,importlib.util as u;from unittest import mock;s=u.spec_from_file_location('s82','04_Config/scripts/script_82_final_detection.py');m=u.module_from_spec(s);s.loader.exec_module(m);d=json.load(open('02_Analisis/alerts/alert_4rHDzksmiLC7Lr9T1uxim9bmFHz7d5Y4wNMWe67zpump_2026-12-31_070304.json',encoding='utf-8'));d=d.get('4rHDzksmiLC7Lr9T1uxim9bmFHz7d5Y4wNMWe67zpump',d);p=mock.patch('time.time',return_value=1798700584);p.start();print(m.SCORING_VERSION,m.score_token(d['token'],d.get('dexscreener')))"
  ```

- **Regenerar este dossier:** `python 04_Config/scripts/script_113_dossier_builder.py --mint 4rHDzksmiLC7Lr9T1uxim9bmFHz7d5Y4wNMWe67zpump --chain solana --stdout`
- **Métrica dual de todas las alertas en sombra:** `python 04_Config/scripts/monitor_shadow.py`
- **Dossier:** versión 1.0 · armado 31/12/2026 11:11 UTC · modo live · huella de los datos de entrada (SHA-256 de `inputs` del .json): `bb5f726899ea93ec…`
