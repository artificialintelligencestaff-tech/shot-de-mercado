# SX3protocol  (SX3) — dossier

🎴 Memecoin en Solana (lanzada en pump.fun, migrada a pumpswap) · precio $0,0002032 · liquidez $28.698 · mcap $202.911 (al detectar)  
Detectado el 02/01/2027 02:08 UTC por: WS score alto, MCap > $100K, Volumen alto (score 100, scorer 7.2.1+early-0.2)  
Cómo adquirirlo: Phantom → Jupiter · slippage 5%  
Ventana de la señal: hasta el 04/01/2027 02:08 UTC (< 48 h) · vigente: quedan 34,1 h  
Material educativo y documentación del método. No es asesoría financiera.  

---

## 🛒 1. Cómo adquirir SX3

Estudio de cómo se adquiere SX3, con los datos de su par.

**Ruta en Solana:** Phantom (https://phantom.app) o Solflare (https://solflare.com) → fondear con SOL o USDC → Jupiter (https://jup.ag) · alternativas: Raydium (https://raydium.io), Orca (https://www.orca.so)

La liquidez principal está en **raydium**; un agregador como Jupiter enruta la orden hacia ese pool.

Ruta por exchange centralizado: no cotiza en Binance ni en Coinbase (consulta 02/01/2027 16:03 UTC; CoinGecko sin pares de este contrato en esos exchanges).

### 1.1 Estudio de liquidez del par

| Momento | Pool principal | Liquidez (L) | Slippage sugerido | Impacto $100 | Impacto $1.000 | Impacto $10.000 | Orden con prima 1% | Orden con prima 3% |
|---|---|---|---|---|---|---|---|---|
| al detectar · 02/01/2027 02:08 UTC | pumpswap `GGWswR4…J1sB` | $28.698 | 10% | 0,697% | 6,969% | 69,690% | $143 | $430 |
| consulta 02/01/2027 16:03 UTC | raydium `AijbtA3…1kG1` | $54.933 | 5% | 0,364% | 3,641% | 36,408% | $275 | $824 |

Modelo: pool de producto constante sin comisiones, con la mitad de L del lado cotizado. La prima del precio promedio de ejecución sobre el spot es **2Δ/L**; el tamaño con prima x es **Δ = x·L/2**. Un agregador puede repartir la orden entre pools. Sin L conocida (bonding curve), el monto exacto lo muestra el DEX. Slippage por tramo de L [H, doc 24 §1.2].

### 1.2 Pasos

1. Instalar la wallet: Phantom (https://phantom.app) o Solflare (https://solflare.com)
2. Fondearla con SOL o USDC, comprados en Binance, Coinbase o Kraken y enviados a la dirección de la wallet. Dejar un resto de SOL para las comisiones de red
3. Conectar la wallet a Jupiter (https://jup.ag); la liquidez principal está en raydium
4. Pegar el mint y verificar que coincide carácter por carácter: `E4LGPw8ARkeBbcbtT4u25JjGtsWsn1BWcMbMkHFJpump`
5. Configurar el slippage: 5% (liquidez $54.933, consulta 02/01/2027 16:03 UTC)
6. Verificar el contrato en Solscan (https://solscan.io/token/E4LGPw8ARkeBbcbtT4u25JjGtsWsn1BWcMbMkHFJpump) y el par en DexScreener (https://dexscreener.com/solana/AijbtA3fub3hXj7rXvcCvfTJxvY1X9cECru7zAtx1kG1); mint authority / freeze authority: revocada / revocada · holders 1.210 · top-10 92,87% (consulta 02/01/2027 16:03 UTC)
7. Ejecutar el swap
8. Confirmar la transacción en Solscan. Si el token no aparece en la wallet, agregarlo pegando el mint

### 1.3 Verificación previa

- Contrato en Solscan: https://solscan.io/token/E4LGPw8ARkeBbcbtT4u25JjGtsWsn1BWcMbMkHFJpump
- Par en DexScreener: https://dexscreener.com/solana/AijbtA3fub3hXj7rXvcCvfTJxvY1X9cECru7zAtx1kG1
- Página del lanzamiento (pump.fun): https://pump.fun/coin/E4LGPw8ARkeBbcbtT4u25JjGtsWsn1BWcMbMkHFJpump
- Datos para comparar: mint authority / freeze authority: revocada / revocada · holders 1.210 · top-10 92,87% (consulta 02/01/2027 16:03 UTC)
- [P] enlaces de swap con el par precargado: pendientes de verificación manual de Dirección (doc 24 §1.5); hasta entonces, sitio oficial + mint para pegar

---

## 📊 2. Identificación del activo

| Campo | Valor | Fuente / momento |
|---|---|---|
| Nombre / symbol | SX3protocol  / SX3 | registro de la detección (trending) |
| Mint / contrato | `E4LGPw8ARkeBbcbtT4u25JjGtsWsn1BWcMbMkHFJpump` | registro de la detección |
| Chain / DEX / par | Solana / pumpswap / `GGWswR4GS9ywAPwRggVTpH1fwyh955KtzCa7DuA2J1sB` | DexScreener, al detectar (30 par(es) en la consulta 02/01/2027 16:03 UTC) |
| Deployer | `GUtkfePoJod71yTZsWE7pBCAMq5RaRVAdFUsd6LJkYB9` | RugCheck `creator` |
| Par creado | 01/01/2027 18:02 UTC | DexScreener `pairCreatedAt` |
| Edad del par al detectar / al alertar / ahora | 8,1 h / 8,1 h / 22,0 h | cálculo con `pairCreatedAt` |
| Mint / freeze authority | revocada / revocada | RugCheck y GoPlus, consulta 02/01/2027 16:03 UTC |
| Holders / top-10 | 1.210 / 92,87% | RugCheck `totalHolders` y suma de `topHolders[:10].pct`, consulta 02/01/2027 16:03 UTC |
| Holders efectivos del top-10 | 2,9 | (Σp)² / Σp² sobre el top-10 de RugCheck: 10 = los diez con el mismo peso; 1 = uno concentra todo |
| Liquidez bloqueada | raydium_clmm 0%; pump_fun_amm 100%; orca 0% | RugCheck `markets[].lp.lpLockedPct`, consulta 02/01/2027 16:03 UTC |
| Etiquetas de RugCheck | «Top 10 holders high ownership», «Single holder ownership» | RugCheck `risks[].name` (texto de la fuente), consulta 02/01/2027 16:03 UTC |
| Links | DexScreener: https://dexscreener.com/solana/AijbtA3fub3hXj7rXvcCvfTJxvY1X9cECru7zAtx1kG1 · Solscan: https://solscan.io/token/E4LGPw8ARkeBbcbtT4u25JjGtsWsn1BWcMbMkHFJpump · pump.fun: https://pump.fun/coin/E4LGPw8ARkeBbcbtT4u25JjGtsWsn1BWcMbMkHFJpump · web: https://www.sx3protocol.com/ · web: https://www.sx3protocol.com/SX3Protocol-whitepaper.pdf?v=6 · web: https://app.streamflow.finance/staking/solana/mainnet/CZFgbFo4JdTm2EupfSbjTPU6WcmCxsUwnHvKmuE2f6rB · twitter: https://x.com/SX3Protocol · telegram: https://t.me/SX3Protocol | consulta 02/01/2027 16:03 UTC |

---

## 🧬 3. Naturaleza del activo

- **Tipo:** Memecoin (grupo a: memecoins micro-cap, doc 23) · origen: lanzada en pump.fun, migrada a pumpswap
- **Categoría / narrativa:** CoinGecko: Solana Ecosystem, Meme, Solana Meme, Pump.fun Ecosystem · scanner multi-chain: grupo a (memecoins micro-cap, trending_pools de solana)
- **Qué promete / qué representa:** sin descripción publicada (RugCheck `fileMeta.description` (metadata del token), consulta 02/01/2027 16:03 UTC)
- **Historia:**
  - Par creado el 01/01/2027 18:02 UTC (DexScreener `pairCreatedAt`).
  - Detectado el 02/01/2027 02:08 UTC, con el par a 8,1 h de creado: precio $0,0002032, mcap $202.911, liquidez $28.698.
  - Velas de 1 h de GeckoTerminal (23, desde 01/01/2027 18:00 UTC): apertura $0,0001450 · máximo $0,0002373 (02/01/2027 16:00 UTC) · mínimo $0,0001434 (01/01/2027 18:00 UTC) · último cierre $0,0002351.
  - En la consulta 02/01/2027 16:03 UTC: precio $0,0002378, liquidez $54.933, FDV $235.499.

---

## 🔬 4. Método científico aplicado

**Score:** suma de componentes de `script_82.score_token`, recortada a 0–100. Registrado con el scorer **7.2.1+early-0.2**; vigente: **7.2.1**. Tabla de componentes: Anexo C del doc 24.

**Datos de entrada** (DexScreener vía script_82, al detectar: 02/01/2027 02:08 UTC):

| Dato | Valor |
|---|---|
| Precio | $0,0002032 |
| Liquidez | $28.698 |
| MCap | $202.911 |
| Volumen 24 h | $417.180 |
| Cambio 24 h | +687% |
| Cambio m5 / h1 | -1,5% / +14,6% |
| Volumen m5 / h1 | $2.645 / $33.340 |
| Trades m5 (compras / ventas) | 47 / 19 |
| Edad del par | 8,1 h |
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

Desglose reconstruido desde los motivos registrados; suma 100 = score registrado 100 [V].

| Componente | Condición | Valor observado | Puntos |
|---|---|---|---|
| Score del feed | score WS × 0,3 | WS 75 × 0,3 | +22,6 |
| MCap | ≥ $100K | $202.911 | +15 |
| Volumen 24 h | ≥ $100K | $417.180 | +15 |
| Buy pressure m5 | > 60% (par maduro) | 71% | +25 |
| Volumen m5 | > $1K (par maduro) | $2.645 | +10 |
| Liquidez | ≥ $20K | $28.698 | +5 |
| Cambio 24 h | ≥ +50% | +687% | +10 |
| Sobrecompra | cambio 24 h > 500% con liq/mcap ≥ 3% | +687% · liq/mcap 14,1% | +0 |
| **Total** | recortado a 0–100 |  | **100** |

**Recalculado con el scorer vigente 7.2.1** sobre los mismos datos (reloj fijado en 2027-01-02T02:08:08+00:00, sin estado previo): **100** · motivos: WS score alto, MCap > $100K, Volumen alto, Buy pressure >60%, Volumen activo m5 (>$1K), Liquidez mínima, Pump 24h, SOBRECOMPRA MEDIA (>500%) + liq/mcap=14.1% >=3% (sin penalización).

**Población** (scorer 7.2.1, 02_Analisis/shadow_v4/_accumulated.json): 151 de 49.722 tokens analizados (0,30%) quedan ≥ 56. Con score 100, este activo queda en el percentil 99,9 de esa población.
**Baseline de la primaria:** 10,5% (tasa de la población sin filtro, doc 22 §1.1).

---

## ⏱️ 6. Vigencia estimada

- **Ventana operativa:** < 48 h desde 02/01/2027 02:08 UTC, hasta 04/01/2027 02:08 UTC · vigente: quedan 34,1 h.
- **Aceleración al detectar:** cambio m5 -1,5% · h1 +14,6% · h24 +687% · volumen m5/h1 0,08 · edad del par 8,1 h.
- **Precio de entrada** (alerta): $0,0002032.
- **Consulta 02/01/2027 16:03 UTC:** $0,0002378 (+17,0% vs la entrada).
- **Métrica dual de este activo:** n/d (sin consulta de velas).
- **Duración histórica de eventos similares** (aciertos primarios del legado v7.1, n = 38 de 75 con velas, medianas): máximo +113% · mínimo posterior -99,6% · último precio a 48 h -99,5%.

---

## 📚 7. Fuentes verificables

- **Registro de la detección:** `02_Analisis/alerts/alert_E4LGPw8ARkeBbcbtT4u25JjGtsWsn1BWcMbMkHFJpump_2027-01-02_020808.json` · blob `584ba08e8fd2d6ff8451710ab9bae7acf68993cb` · commit `2f60954` (2027-01-02T15:54:14Z)
- **Archivo de la corrida:** `01_Datos_Crudos/final_detection/detection_2027-01-02_020041.json` · blob `9721b3bb5ed4ca738e62c984f56831cdfe6407d3` · commit `2f60954` (2027-01-02T15:54:14Z)
- **Alerta:** `02_Analisis/alerts/_all_alerts.json`, timestamp `2027-01-02_020808`, status `active_tracking`.
- **Consultas:**
  - DexScreener (vía script_82): https://api.dexscreener.com/latest/dex/tokens/E4LGPw8ARkeBbcbtT4u25JjGtsWsn1BWcMbMkHFJpump · registro · 02/01/2027 02:08 UTC
  - DexScreener: https://api.dexscreener.com/latest/dex/tokens/E4LGPw8ARkeBbcbtT4u25JjGtsWsn1BWcMbMkHFJpump · HTTP 200 · 02/01/2027 16:03 UTC
  - RugCheck: https://api.rugcheck.xyz/v1/tokens/E4LGPw8ARkeBbcbtT4u25JjGtsWsn1BWcMbMkHFJpump/report · HTTP 200 · 02/01/2027 16:03 UTC
  - GoPlus: https://api.gopluslabs.io/api/v1/solana/token_security?contract_addresses=E4LGPw8ARkeBbcbtT4u25JjGtsWsn1BWcMbMkHFJpump · HTTP 200 · 02/01/2027 16:03 UTC
  - GeckoTerminal (velas 1 h): https://api.geckoterminal.com/api/v2/networks/solana/pools/AijbtA3fub3hXj7rXvcCvfTJxvY1X9cECru7zAtx1kG1/ohlcv/hour?limit=1000 · HTTP 200 · 02/01/2027 16:03 UTC
  - CoinGecko (ficha por contrato): https://api.coingecko.com/api/v3/coins/solana/contract/E4LGPw8ARkeBbcbtT4u25JjGtsWsn1BWcMbMkHFJpump · HTTP 200 · 02/01/2027 16:03 UTC
  - Binance (data-api): https://data-api.binance.vision/api/v3/exchangeInfo?symbol=SX3USDT · HTTP 400 · 02/01/2027 16:03 UTC
  - Coinbase (API pública): https://api.exchange.coinbase.com/products/SX3-USD · HTTP 404 · 02/01/2027 16:03 UTC
- **Consistencia entre fuentes** (diferencia relativa):
  - Liquidez DexScreener vs RugCheck: $54.933 vs $97.006 → 43,37%
  - Precio DexScreener vs último cierre 1 h de GeckoTerminal: $0,0002378 vs $0,0002351 → 1,15%
- **Auditar el score** (desde la raíz del repo; reloj fijado en el momento de la detección):

  ```bash
  python -c "import json,importlib.util as u;from unittest import mock;s=u.spec_from_file_location('s82','04_Config/scripts/script_82_final_detection.py');m=u.module_from_spec(s);s.loader.exec_module(m);d=json.load(open('02_Analisis/alerts/alert_E4LGPw8ARkeBbcbtT4u25JjGtsWsn1BWcMbMkHFJpump_2027-01-02_020808.json',encoding='utf-8'));d=d.get('E4LGPw8ARkeBbcbtT4u25JjGtsWsn1BWcMbMkHFJpump',d);p=mock.patch('time.time',return_value=1798855688);p.start();print(m.SCORING_VERSION,m.score_token(d['token'],d.get('dexscreener')))"
  ```

- **Regenerar este dossier:** `python 04_Config/scripts/script_113_dossier_builder.py --mint E4LGPw8ARkeBbcbtT4u25JjGtsWsn1BWcMbMkHFJpump --chain solana --stdout`
- **Métrica dual de todas las alertas en sombra:** `python 04_Config/scripts/monitor_shadow.py`
- **Dossier:** versión 1.0 · armado 02/01/2027 16:03 UTC · modo live · huella de los datos de entrada (SHA-256 de `inputs` del .json): `c134e1a7fd5f2cdb…`
