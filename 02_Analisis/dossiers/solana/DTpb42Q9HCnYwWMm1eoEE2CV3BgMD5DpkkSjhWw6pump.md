# Butthole Intelligence (BI) — dossier

🎴 Memecoin en Solana (lanzada en pump.fun, migrada a pumpswap) · precio $0,0001309 · liquidez $45.118 · mcap $130.880 (al detectar)  
Detectado el 15/12/2026 08:27 UTC por: WS score alto, MCap > $100K, Volumen masivo (score 100, scorer 7.2.1)  
Cómo adquirirlo: Phantom → Jupiter · slippage 10%  
Ventana de la señal: hasta el 17/12/2026 08:27 UTC (< 48 h) · vigente: quedan 48,0 h  
Material educativo y documentación del método. No es asesoría financiera.  

---

## 🛒 1. Cómo adquirir BI

Estudio de cómo se adquiere BI, con los datos de su par.

**Ruta en Solana:** Phantom (https://phantom.app) o Solflare (https://solflare.com) → fondear con SOL o USDC → Jupiter (https://jup.ag) · alternativas: Raydium (https://raydium.io), Orca (https://www.orca.so)

La liquidez principal está en **pumpswap**; un agregador como Jupiter enruta la orden hacia ese pool.

Ruta por exchange centralizado: no cotiza en Binance ni en Coinbase (consulta 15/12/2026 08:27 UTC; CoinGecko n/d).

### 1.1 Estudio de liquidez del par

| Momento | Pool principal | Liquidez (L) | Slippage sugerido | Impacto $100 | Impacto $1.000 | Impacto $10.000 | Orden con prima 1% | Orden con prima 3% |
|---|---|---|---|---|---|---|---|---|
| al detectar · 15/12/2026 08:27 UTC | pumpswap `CHHqjAK…WYN6` | $45.118 | 10% | 0,443% | 4,433% | 44,328% | $226 | $677 |
| consulta 15/12/2026 08:27 UTC | pumpswap `CHHqjAK…WYN6` | $45.242 | 10% | 0,442% | 4,421% | 44,207% | $226 | $679 |

Modelo: pool de producto constante sin comisiones, con la mitad de L del lado cotizado. La prima del precio promedio de ejecución sobre el spot es **2Δ/L**; el tamaño con prima x es **Δ = x·L/2**. Un agregador puede repartir la orden entre pools. Sin L conocida (bonding curve), el monto exacto lo muestra el DEX. Slippage por tramo de L [H, doc 24 §1.2].

### 1.2 Pasos

1. Instalar la wallet: Phantom (https://phantom.app) o Solflare (https://solflare.com)
2. Fondearla con SOL o USDC, comprados en Binance, Coinbase o Kraken y enviados a la dirección de la wallet. Dejar un resto de SOL para las comisiones de red
3. Conectar la wallet a Jupiter (https://jup.ag); la liquidez principal está en pumpswap
4. Pegar el mint y verificar que coincide carácter por carácter: `DTpb42Q9HCnYwWMm1eoEE2CV3BgMD5DpkkSjhWw6pump`
5. Configurar el slippage: 10% (liquidez $45.242, consulta 15/12/2026 08:27 UTC)
6. Verificar el contrato en Solscan (https://solscan.io/token/DTpb42Q9HCnYwWMm1eoEE2CV3BgMD5DpkkSjhWw6pump) y el par en DexScreener (https://dexscreener.com/solana/CHHqjAKpGkg8Qqe4GrXrfQWc2JZu7KJh11GrGAU4WYN6); mint authority / freeze authority: revocada / revocada · holders 8.030 · top-10 29,33% (consulta 15/12/2026 08:27 UTC)
7. Ejecutar el swap
8. Confirmar la transacción en Solscan. Si el token no aparece en la wallet, agregarlo pegando el mint

### 1.3 Verificación previa

- Contrato en Solscan: https://solscan.io/token/DTpb42Q9HCnYwWMm1eoEE2CV3BgMD5DpkkSjhWw6pump
- Par en DexScreener: https://dexscreener.com/solana/CHHqjAKpGkg8Qqe4GrXrfQWc2JZu7KJh11GrGAU4WYN6
- Página del lanzamiento (pump.fun): https://pump.fun/coin/DTpb42Q9HCnYwWMm1eoEE2CV3BgMD5DpkkSjhWw6pump
- Datos para comparar: mint authority / freeze authority: revocada / revocada · holders 8.030 · top-10 29,33% (consulta 15/12/2026 08:27 UTC)
- [P] enlaces de swap con el par precargado: pendientes de verificación manual de Dirección (doc 24 §1.5); hasta entonces, sitio oficial + mint para pegar

---

## 📊 2. Identificación del activo

| Campo | Valor | Fuente / momento |
|---|---|---|
| Nombre / symbol | Butthole Intelligence / BI | registro de la detección (trending) |
| Mint / contrato | `DTpb42Q9HCnYwWMm1eoEE2CV3BgMD5DpkkSjhWw6pump` | registro de la detección |
| Chain / DEX / par | Solana / pumpswap / `CHHqjAKpGkg8Qqe4GrXrfQWc2JZu7KJh11GrGAU4WYN6` | DexScreener, al detectar (2 par(es) en la consulta 15/12/2026 08:27 UTC) |
| Deployer | `Fyod7DTnRkNALxUDJAdMpKDxHs2CU32bRqv2GRNnRUWE` | RugCheck `creator` |
| Par creado | 14/12/2026 23:31 UTC | DexScreener `pairCreatedAt` |
| Edad del par al detectar / al alertar / ahora | 8,9 h / 8,9 h / 8,9 h | cálculo con `pairCreatedAt` |
| Mint / freeze authority | revocada / revocada | RugCheck y GoPlus, consulta 15/12/2026 08:27 UTC |
| Holders / top-10 | 8.030 / 29,33% | RugCheck `totalHolders` y suma de `topHolders[:10].pct`, consulta 15/12/2026 08:27 UTC |
| Holders efectivos del top-10 | 2,5 | (Σp)² / Σp² sobre el top-10 de RugCheck: 10 = los diez con el mismo peso; 1 = uno concentra todo |
| Liquidez bloqueada | pump_fun_amm 51% | RugCheck `markets[].lp.lpLockedPct`, consulta 15/12/2026 08:27 UTC |
| Etiquetas de RugCheck | «Low amount of LP Providers» | RugCheck `risks[].name` (texto de la fuente), consulta 15/12/2026 08:27 UTC |
| Links | DexScreener: https://dexscreener.com/solana/CHHqjAKpGkg8Qqe4GrXrfQWc2JZu7KJh11GrGAU4WYN6 · Solscan: https://solscan.io/token/DTpb42Q9HCnYwWMm1eoEE2CV3BgMD5DpkkSjhWw6pump · pump.fun: https://pump.fun/coin/DTpb42Q9HCnYwWMm1eoEE2CV3BgMD5DpkkSjhWw6pump · web: https://buttholeintel.fun · twitter: https://x.com/ButtholeIntel | consulta 15/12/2026 08:27 UTC |

---

## 🧬 3. Naturaleza del activo

- **Tipo:** Memecoin (grupo a: memecoins micro-cap, doc 23) · origen: lanzada en pump.fun, migrada a pumpswap
- **Categoría / narrativa:** n/d (sin categoría de CoinGecko consultada; sin narrativa en el registro curado)
- **Qué promete / qué representa:** sin descripción publicada (RugCheck `fileMeta.description` (metadata del token), consulta 15/12/2026 08:27 UTC)
- **Historia:**
  - Par creado el 14/12/2026 23:31 UTC (DexScreener `pairCreatedAt`).
  - Detectado el 15/12/2026 08:27 UTC, con el par a 8,9 h de creado: precio $0,0001309, mcap $130.880, liquidez $45.118.
  - Velas de 1 h de GeckoTerminal (10, desde 14/12/2026 23:00 UTC): apertura $0,00004566 · máximo $0,0002648 (15/12/2026 00:00 UTC) · mínimo $0,00003625 (14/12/2026 23:00 UTC) · último cierre $0,0001291.
  - En la consulta 15/12/2026 08:27 UTC: precio $0,0001316, liquidez $45.242, FDV $131.568.

---

## 🔬 4. Método científico aplicado

**Score:** suma de componentes de `script_82.score_token`, recortada a 0–100. Registrado con el scorer **7.2.1**; vigente: **7.2.1**. Tabla de componentes: Anexo C del doc 24.

**Datos de entrada** (DexScreener vía script_82, al detectar: 15/12/2026 08:27 UTC):

| Dato | Valor |
|---|---|
| Precio | $0,0001309 |
| Liquidez | $45.118 |
| MCap | $130.880 |
| Volumen 24 h | $1.100.597 |
| Cambio 24 h | +186% |
| Cambio m5 / h1 | +3,2% / +13,5% |
| Volumen m5 / h1 | $3.094 / $43.891 |
| Trades m5 (compras / ventas) | 511 / 265 |
| Edad del par | 8,9 h |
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

Desglose reconstruido desde los motivos registrados; suma 100 = score registrado 100 [V].

| Componente | Condición | Valor observado | Puntos |
|---|---|---|---|
| Score del feed | score WS × 0,3 | WS 72 × 0,3 | +21,7 |
| MCap | ≥ $100K | $130.880 | +15 |
| Volumen 24 h | ≥ $1M | $1.100.597 | +20 |
| Buy pressure m5 | > 60% (par maduro) | 66% | +25 |
| Momentum | m5 > 0 y h1 > 0 (par maduro) | m5 +3,2% · h1 +13,5% | +20 |
| Volumen m5 | > $1K (par maduro) | $3.094 | +10 |
| Liquidez | ≥ $20K | $45.118 | +5 |
| Cambio 24 h | ≥ +50% | +186% | +10 |
| **Total** | recortado a 0–100 |  | **100** |

**Recalculado con el scorer vigente 7.2.1** sobre los mismos datos (reloj fijado en 2026-12-15T08:27:25+00:00, sin estado previo): **100** · motivos: WS score alto, MCap > $100K, Volumen masivo, Buy pressure >60%, Momentum corto+medio positivo, Volumen activo m5 (>$1K), Liquidez mínima, Pump 24h.

**Población** (scorer 7.2.1, 02_Analisis/shadow_v4/_accumulated.json): 125 de 48.191 tokens analizados (0,26%) quedan ≥ 56. Con score 100, este activo queda en el percentil 99,9 de esa población.
**Baseline de la primaria:** 10,5% (tasa de la población sin filtro, doc 22 §1.1).

---

## ⏱️ 6. Vigencia estimada

- **Ventana operativa:** < 48 h desde 15/12/2026 08:27 UTC, hasta 17/12/2026 08:27 UTC · vigente: quedan 48,0 h.
- **Aceleración al detectar:** cambio m5 +3,2% · h1 +13,5% · h24 +186% · volumen m5/h1 0,07 · edad del par 8,9 h.
- **Precio de entrada** (alerta): $0,0001309.
- **Consulta 15/12/2026 08:27 UTC:** $0,0001316 (+0,5% vs la entrada).
- **Métrica dual de este activo:** n/d (sin consulta de velas).
- **Duración histórica de eventos similares** (aciertos primarios del legado v7.1, n = 38 de 75 con velas, medianas): máximo +113% · mínimo posterior -99,6% · último precio a 48 h -99,5%.

---

## 📚 7. Fuentes verificables

- **Registro de la detección:** `02_Analisis/alerts/alert_DTpb42Q9HCnYwWMm1eoEE2CV3BgMD5DpkkSjhWw6pump_2026-12-15_082737.json` · blob `2e28212b29d1a0340ecdfc869cdcb816711c7d78` · commit pendiente (archivo sin commitear)
- **Archivo de la corrida:** `01_Datos_Crudos/final_detection/detection_2026-12-15_082215.json` · blob `f2f72f8e27ad2923bbddc901fdfe833e56c77d57` · commit pendiente (archivo sin commitear)
- **Alerta:** `02_Analisis/alerts/_all_alerts.json`, timestamp `2026-12-15_082737`, status `active_tracking`.
- **Consultas:**
  - DexScreener (vía script_82): https://api.dexscreener.com/latest/dex/tokens/DTpb42Q9HCnYwWMm1eoEE2CV3BgMD5DpkkSjhWw6pump · registro · 15/12/2026 08:27 UTC
  - DexScreener: https://api.dexscreener.com/latest/dex/tokens/DTpb42Q9HCnYwWMm1eoEE2CV3BgMD5DpkkSjhWw6pump · HTTP 200 · 15/12/2026 08:27 UTC
  - RugCheck: https://api.rugcheck.xyz/v1/tokens/DTpb42Q9HCnYwWMm1eoEE2CV3BgMD5DpkkSjhWw6pump/report · HTTP 200 · 15/12/2026 08:27 UTC
  - GoPlus: https://api.gopluslabs.io/api/v1/solana/token_security?contract_addresses=DTpb42Q9HCnYwWMm1eoEE2CV3BgMD5DpkkSjhWw6pump · HTTP 200 · 15/12/2026 08:27 UTC
  - GeckoTerminal (velas 1 h): https://api.geckoterminal.com/api/v2/networks/solana/pools/CHHqjAKpGkg8Qqe4GrXrfQWc2JZu7KJh11GrGAU4WYN6/ohlcv/hour?limit=1000 · HTTP 200 · 15/12/2026 08:27 UTC
  - CoinGecko (ficha por contrato): https://api.coingecko.com/api/v3/coins/solana/contract/DTpb42Q9HCnYwWMm1eoEE2CV3BgMD5DpkkSjhWw6pump · HTTP 429 · 15/12/2026 08:27 UTC
  - Binance (data-api): https://data-api.binance.vision/api/v3/exchangeInfo?symbol=BIUSDT · HTTP 400 · 15/12/2026 08:27 UTC
  - Coinbase (API pública): https://api.exchange.coinbase.com/products/BI-USD · HTTP 404 · 15/12/2026 08:27 UTC
- **Consistencia entre fuentes** (diferencia relativa):
  - Liquidez DexScreener vs RugCheck: $45.242 vs $45.236 → 0,01%
  - Precio DexScreener vs último cierre 1 h de GeckoTerminal: $0,0001316 vs $0,0001291 → 1,89%
- **Auditar el score** (desde la raíz del repo; reloj fijado en el momento de la detección):

  ```bash
  python -c "import json,importlib.util as u;from unittest import mock;s=u.spec_from_file_location('s82','04_Config/scripts/script_82_final_detection.py');m=u.module_from_spec(s);s.loader.exec_module(m);d=json.load(open('02_Analisis/alerts/alert_DTpb42Q9HCnYwWMm1eoEE2CV3BgMD5DpkkSjhWw6pump_2026-12-15_082737.json',encoding='utf-8'));d=d.get('DTpb42Q9HCnYwWMm1eoEE2CV3BgMD5DpkkSjhWw6pump',d);p=mock.patch('time.time',return_value=1797323245);p.start();print(m.SCORING_VERSION,m.score_token(d['token'],d.get('dexscreener')))"
  ```

- **Regenerar este dossier:** `python 04_Config/scripts/script_113_dossier_builder.py --mint DTpb42Q9HCnYwWMm1eoEE2CV3BgMD5DpkkSjhWw6pump --chain solana --stdout`
- **Métrica dual de todas las alertas en sombra:** `python 04_Config/scripts/monitor_shadow.py`
- **Dossier:** versión 1.0 · armado 15/12/2026 08:27 UTC · modo live · huella de los datos de entrada (SHA-256 de `inputs` del .json): `2fbe758783695d89…`
