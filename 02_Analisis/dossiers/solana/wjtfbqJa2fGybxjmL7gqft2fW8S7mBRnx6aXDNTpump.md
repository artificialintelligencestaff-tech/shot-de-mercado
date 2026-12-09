# Satoshi Inu (SATINU) — dossier

🎴 Memecoin en Solana (lanzada en pump.fun, migrada a pumpswap) · precio $0,0002442 · liquidez $35.505 · mcap $244.176 (al detectar)  
Detectado el 08/12/2026 20:17 UTC por: WS score alto, MCap > $100K, Volumen masivo (score 60, scorer 7.2.1+early-0.2)  
Cómo adquirirlo: Phantom → Jupiter · slippage 10%  
Ventana de la señal: hasta el 10/12/2026 20:17 UTC (< 48 h) · vigente: quedan 41,9 h  
Material educativo y documentación del método. No es asesoría financiera.  

---

## 🛒 1. Cómo adquirir SATINU

Estudio de cómo se adquiere SATINU, con los datos de su par.

**Ruta en Solana:** Phantom (https://phantom.app) o Solflare (https://solflare.com) → fondear con SOL o USDC → Jupiter (https://jup.ag) · alternativas: Raydium (https://raydium.io), Orca (https://www.orca.so)

La liquidez principal está en **pumpswap**; un agregador como Jupiter enruta la orden hacia ese pool.

Ruta por exchange centralizado: no cotiza en Binance ni en Coinbase (consulta 09/12/2026 02:21 UTC; CoinGecko sin ficha para este contrato).

### 1.1 Estudio de liquidez del par

| Momento | Pool principal | Liquidez (L) | Slippage sugerido | Impacto $100 | Impacto $1.000 | Impacto $10.000 | Orden con prima 1% | Orden con prima 3% |
|---|---|---|---|---|---|---|---|---|
| al detectar · 08/12/2026 20:17 UTC | pumpswap `EqPDoXh…jH9k` | $35.505 | 10% | 0,563% | 5,633% | 56,330% | $178 | $533 |
| consulta 09/12/2026 02:21 UTC | pumpswap `EqPDoXh…jH9k` | $1.973 | 10% | 10,136% | 101,365% | 1.013,649% | $10 | $30 |

Modelo: pool de producto constante sin comisiones, con la mitad de L del lado cotizado. La prima del precio promedio de ejecución sobre el spot es **2Δ/L**; el tamaño con prima x es **Δ = x·L/2**. Un agregador puede repartir la orden entre pools. Sin L conocida (bonding curve), el monto exacto lo muestra el DEX. Slippage por tramo de L [H, doc 24 §1.2].

### 1.2 Pasos

1. Instalar la wallet: Phantom (https://phantom.app) o Solflare (https://solflare.com)
2. Fondearla con SOL o USDC, comprados en Binance, Coinbase o Kraken y enviados a la dirección de la wallet. Dejar un resto de SOL para las comisiones de red
3. Conectar la wallet a Jupiter (https://jup.ag); la liquidez principal está en pumpswap
4. Pegar el mint y verificar que coincide carácter por carácter: `wjtfbqJa2fGybxjmL7gqft2fW8S7mBRnx6aXDNTpump`
5. Configurar el slippage: 10% (liquidez $1.973, consulta 09/12/2026 02:21 UTC)
6. Verificar el contrato en Solscan (https://solscan.io/token/wjtfbqJa2fGybxjmL7gqft2fW8S7mBRnx6aXDNTpump) y el par en DexScreener (https://dexscreener.com/solana/EqPDoXhYAgtupSPYUXnGxWyiGNKH1ZiFCVqCDJvQjH9k); mint authority / freeze authority: revocada / revocada · holders 7.061 · top-10 97,86% (consulta 09/12/2026 02:21 UTC)
7. Ejecutar el swap
8. Confirmar la transacción en Solscan. Si el token no aparece en la wallet, agregarlo pegando el mint

### 1.3 Verificación previa

- Contrato en Solscan: https://solscan.io/token/wjtfbqJa2fGybxjmL7gqft2fW8S7mBRnx6aXDNTpump
- Par en DexScreener: https://dexscreener.com/solana/EqPDoXhYAgtupSPYUXnGxWyiGNKH1ZiFCVqCDJvQjH9k
- Página del lanzamiento (pump.fun): https://pump.fun/coin/wjtfbqJa2fGybxjmL7gqft2fW8S7mBRnx6aXDNTpump
- Datos para comparar: mint authority / freeze authority: revocada / revocada · holders 7.061 · top-10 97,86% (consulta 09/12/2026 02:21 UTC)
- [P] enlaces de swap con el par precargado: pendientes de verificación manual de Dirección (doc 24 §1.5); hasta entonces, sitio oficial + mint para pegar

---

## 📊 2. Identificación del activo

| Campo | Valor | Fuente / momento |
|---|---|---|
| Nombre / symbol | Satoshi Inu / SATINU | registro de la detección (trending) |
| Mint / contrato | `wjtfbqJa2fGybxjmL7gqft2fW8S7mBRnx6aXDNTpump` | registro de la detección |
| Chain / DEX / par | Solana / pumpswap / `EqPDoXhYAgtupSPYUXnGxWyiGNKH1ZiFCVqCDJvQjH9k` | DexScreener, al detectar (3 par(es) en la consulta 09/12/2026 02:21 UTC) |
| Deployer | `EGGuvXireJ5CVbpBpkAFNFeo3x9yBG16P6ztQGcrYP9n` | RugCheck `creator` |
| Par creado | 07/12/2026 04:47 UTC | DexScreener `pairCreatedAt` |
| Edad del par al detectar / al alertar / ahora | 39,5 h / 39,5 h / 45,6 h | cálculo con `pairCreatedAt` |
| Mint / freeze authority | revocada / revocada | RugCheck y GoPlus, consulta 09/12/2026 02:21 UTC |
| Holders / top-10 | 7.061 / 97,86% | RugCheck `totalHolders` y suma de `topHolders[:10].pct`, consulta 09/12/2026 02:21 UTC |
| Holders efectivos del top-10 | 1,2 | (Σp)² / Σp² sobre el top-10 de RugCheck: 10 = los diez con el mismo peso; 1 = uno concentra todo |
| Liquidez bloqueada | pump_fun_amm 100%; pump_fun_amm 0%; pump_fun_amm 100% | RugCheck `markets[].lp.lpLockedPct`, consulta 09/12/2026 02:21 UTC |
| Etiquetas de RugCheck | «Creator history of rugged tokens», «Low Liquidity» | RugCheck `risks[].name` (texto de la fuente), consulta 09/12/2026 02:21 UTC |
| Links | DexScreener: https://dexscreener.com/solana/EqPDoXhYAgtupSPYUXnGxWyiGNKH1ZiFCVqCDJvQjH9k · Solscan: https://solscan.io/token/wjtfbqJa2fGybxjmL7gqft2fW8S7mBRnx6aXDNTpump · pump.fun: https://pump.fun/coin/wjtfbqJa2fGybxjmL7gqft2fW8S7mBRnx6aXDNTpump · web: https://satinuz.space · twitter: https://x.com/thesatinu | consulta 09/12/2026 02:21 UTC |

---

## 🧬 3. Naturaleza del activo

- **Tipo:** Memecoin (grupo a: memecoins micro-cap, doc 23) · origen: lanzada en pump.fun, migrada a pumpswap
- **Categoría / narrativa:** scanner multi-chain: grupo a (memecoins micro-cap, trending_pools de solana)
- **Qué promete / qué representa:** sin descripción publicada (RugCheck `fileMeta.description` (metadata del token), consulta 09/12/2026 02:21 UTC)
- **Historia:**
  - Par creado el 07/12/2026 04:47 UTC (DexScreener `pairCreatedAt`).
  - Detectado el 08/12/2026 20:17 UTC, con el par a 39,5 h de creado: precio $0,0002442, mcap $244.176, liquidez $35.505.
  - Velas de 1 h de GeckoTerminal (47, desde 07/12/2026 04:00 UTC): apertura $0,00009213 · máximo $0,005717 (07/12/2026 20:00 UTC) · mínimo $0,000001671 (09/12/2026 02:00 UTC) · último cierre $0,000001671.
  - En la consulta 09/12/2026 02:21 UTC: precio $0,000001651, liquidez $1.973, FDV $1.651.

---

## 🔬 4. Método científico aplicado

**Score:** suma de componentes de `script_82.score_token`, recortada a 0–100. Registrado con el scorer **7.2.1+early-0.2**; vigente: **7.2.1**. Tabla de componentes: Anexo C del doc 24.

**Datos de entrada** (DexScreener vía script_82, al detectar: 08/12/2026 20:17 UTC):

| Dato | Valor |
|---|---|
| Precio | $0,0002442 |
| Liquidez | $35.505 |
| MCap | $244.176 |
| Volumen 24 h | $1.634.064 |
| Cambio 24 h | -90% |
| Cambio m5 / h1 | +0,8% / +0,7% |
| Volumen m5 / h1 | $2.314 / $33.779 |
| Trades m5 (compras / ventas) | 462 / 292 |
| Edad del par | 39,5 h |
| Score del feed (WS) | 69 |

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
| Score del feed | score WS × 0,3 | WS 69 × 0,3 | +20,8 |
| MCap | ≥ $100K | $244.176 | +15 |
| Volumen 24 h | ≥ $1M | $1.634.064 | +20 |
| Buy pressure m5 | > 60% (par maduro) | 61% | +25 |
| Momentum | m5 > 0 y h1 > 0 (par maduro) | m5 +0,8% · h1 +0,7% | +20 |
| Volumen m5 | > $1K (par maduro) | $2.314 | +10 |
| Par viejo | edad > 24 h | edad 39,5 h | -50 |
| Liquidez | ≥ $20K | $35.505 | +5 |
| Cambio 24 h | ≤ −30% | -90% | -5 |
| **Total** | recortado a 0–100 |  | **60** |

**Recalculado con el scorer vigente 7.2.1** sobre los mismos datos (reloj fijado en 2026-12-08T20:17:34+00:00, sin estado previo): **60** · motivos: WS score alto, MCap > $100K, Volumen masivo, Buy pressure >60%, Momentum corto+medio positivo, Volumen activo m5 (>$1K), Par >24h, no nativo pump.fun, Liquidez mínima, Dump 24h.

**Población** (scorer 7.2.1, 02_Analisis/shadow_v4/_accumulated.json): 123 de 48.077 tokens analizados (0,26%) quedan ≥ 56. Con score 60, este activo queda en el percentil 99,8 de esa población.
**Baseline de la primaria:** 10,5% (tasa de la población sin filtro, doc 22 §1.1).

---

## ⏱️ 6. Vigencia estimada

- **Ventana operativa:** < 48 h desde 08/12/2026 20:17 UTC, hasta 10/12/2026 20:17 UTC · vigente: quedan 41,9 h.
- **Aceleración al detectar:** cambio m5 +0,8% · h1 +0,7% · h24 -90% · volumen m5/h1 0,07 · edad del par 39,5 h.
- **Precio de entrada** (alerta): $0,0002442.
- **Consulta 09/12/2026 02:21 UTC:** $0,000001651 (-99,3% vs la entrada).
- **Métrica dual de este activo:** n/d (sin consulta de velas).
- **Duración histórica de eventos similares** (aciertos primarios del legado v7.1, n = 38 de 75 con velas, medianas): máximo +113% · mínimo posterior -99,6% · último precio a 48 h -99,5%.

---

## 📚 7. Fuentes verificables

- **Registro de la detección:** `02_Analisis/alerts/alert_wjtfbqJa2fGybxjmL7gqft2fW8S7mBRnx6aXDNTpump_2026-12-08_201734.json` · blob `5cb41c826a990ae9df615a8c6e8362fe923b6f1a` · commit `be13617` (2026-12-09T01:59:18Z)
- **Alerta:** `02_Analisis/alerts/_all_alerts.json`, timestamp `2026-12-08_201734`, status `active_tracking`.
- **Consultas:**
  - DexScreener (vía script_82): https://api.dexscreener.com/latest/dex/tokens/wjtfbqJa2fGybxjmL7gqft2fW8S7mBRnx6aXDNTpump · registro · 08/12/2026 20:17 UTC
  - DexScreener: https://api.dexscreener.com/latest/dex/tokens/wjtfbqJa2fGybxjmL7gqft2fW8S7mBRnx6aXDNTpump · HTTP 200 · 09/12/2026 02:21 UTC
  - RugCheck: https://api.rugcheck.xyz/v1/tokens/wjtfbqJa2fGybxjmL7gqft2fW8S7mBRnx6aXDNTpump/report · HTTP 200 · 09/12/2026 02:21 UTC
  - GoPlus: https://api.gopluslabs.io/api/v1/solana/token_security?contract_addresses=wjtfbqJa2fGybxjmL7gqft2fW8S7mBRnx6aXDNTpump · HTTP 200 · 09/12/2026 02:21 UTC
  - GeckoTerminal (velas 1 h): https://api.geckoterminal.com/api/v2/networks/solana/pools/EqPDoXhYAgtupSPYUXnGxWyiGNKH1ZiFCVqCDJvQjH9k/ohlcv/hour?limit=1000 · HTTP 200 · 09/12/2026 02:21 UTC
  - CoinGecko (ficha por contrato): https://api.coingecko.com/api/v3/coins/solana/contract/wjtfbqJa2fGybxjmL7gqft2fW8S7mBRnx6aXDNTpump · HTTP 404 · 09/12/2026 02:21 UTC
  - Binance (data-api): https://data-api.binance.vision/api/v3/exchangeInfo?symbol=SATINUUSDT · HTTP 400 · 09/12/2026 02:21 UTC
  - Coinbase (API pública): https://api.exchange.coinbase.com/products/SATINU-USD · HTTP 404 · 09/12/2026 02:21 UTC
- **Consistencia entre fuentes** (diferencia relativa):
  - Liquidez DexScreener vs RugCheck: $1.973 vs $2.384 → 17,25%
  - Precio DexScreener vs último cierre 1 h de GeckoTerminal: $0,000001651 vs $0,000001671 → 1,21%
- **Auditar el score** (desde la raíz del repo; reloj fijado en el momento de la detección):

  ```bash
  python -c "import json,importlib.util as u;from unittest import mock;s=u.spec_from_file_location('s82','04_Config/scripts/script_82_final_detection.py');m=u.module_from_spec(s);s.loader.exec_module(m);d=json.load(open('02_Analisis/alerts/alert_wjtfbqJa2fGybxjmL7gqft2fW8S7mBRnx6aXDNTpump_2026-12-08_201734.json',encoding='utf-8'));d=d.get('wjtfbqJa2fGybxjmL7gqft2fW8S7mBRnx6aXDNTpump',d);p=mock.patch('time.time',return_value=1796761054);p.start();print(m.SCORING_VERSION,m.score_token(d['token'],d.get('dexscreener')))"
  ```

- **Regenerar este dossier:** `python 04_Config/scripts/script_113_dossier_builder.py --mint wjtfbqJa2fGybxjmL7gqft2fW8S7mBRnx6aXDNTpump --chain solana --stdout`
- **Métrica dual de todas las alertas en sombra:** `python 04_Config/scripts/monitor_shadow.py`
- **Dossier:** versión 1.0 · armado 09/12/2026 02:21 UTC · modo live · huella de los datos de entrada (SHA-256 de `inputs` del .json): `f010f1841af2528d…`
