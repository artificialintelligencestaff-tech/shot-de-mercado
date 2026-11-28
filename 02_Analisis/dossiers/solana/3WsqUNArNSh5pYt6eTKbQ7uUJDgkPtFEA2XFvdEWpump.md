# Zerocoin (ZERO) — dossier

🎴 Memecoin en Solana (lanzada en pump.fun, migrada a pumpswap) · precio $0,000001981 · liquidez $2.014 · mcap $1.982 (al detectar)  
Detectado el 28/11/2026 14:02 UTC por: WS score alto, MCap bajo, Volumen masivo (score 100, scorer 7.2.1+early-0.2)  
Cómo adquirirlo: Phantom → Jupiter · slippage 10%  
Ventana de la señal: hasta el 30/11/2026 14:02 UTC (< 48 h) · vigente: quedan 43,3 h  
Material educativo y documentación del método. No es asesoría financiera.  

---

## 🛒 1. Cómo adquirir ZERO

Estudio de cómo se adquiere ZERO, con los datos de su par.

**Ruta en Solana:** Phantom (https://phantom.app) o Solflare (https://solflare.com) → fondear con SOL o USDC → Jupiter (https://jup.ag) · alternativas: Raydium (https://raydium.io), Orca (https://www.orca.so)

La liquidez principal está en **pumpswap**; un agregador como Jupiter enruta la orden hacia ese pool.

Ruta por exchange centralizado: no cotiza en Binance ni en Coinbase (consulta 28/11/2026 18:43 UTC; CoinGecko sin ficha para este contrato).

### 1.1 Estudio de liquidez del par

| Momento | Pool principal | Liquidez (L) | Slippage sugerido | Impacto $100 | Impacto $1.000 | Impacto $10.000 | Orden con prima 1% | Orden con prima 3% |
|---|---|---|---|---|---|---|---|---|
| al detectar · 28/11/2026 14:02 UTC | pumpswap `3tFrHru…bgyz` | $2.014 | 10% | 9,930% | 99,305% | 993,049% | $10 | $30 |
| consulta 28/11/2026 18:43 UTC | pumpswap `3tFrHru…bgyz` | $1.964 | 10% | 10,181% | 101,812% | 1.018,117% | $10 | $29 |

Modelo: pool de producto constante sin comisiones, con la mitad de L del lado cotizado. La prima del precio promedio de ejecución sobre el spot es **2Δ/L**; el tamaño con prima x es **Δ = x·L/2**. Un agregador puede repartir la orden entre pools. Sin L conocida (bonding curve), el monto exacto lo muestra el DEX. Slippage por tramo de L [H, doc 24 §1.2].

### 1.2 Pasos

1. Instalar la wallet: Phantom (https://phantom.app) o Solflare (https://solflare.com)
2. Fondearla con SOL o USDC, comprados en Binance, Coinbase o Kraken y enviados a la dirección de la wallet. Dejar un resto de SOL para las comisiones de red
3. Conectar la wallet a Jupiter (https://jup.ag); la liquidez principal está en pumpswap
4. Pegar el mint y verificar que coincide carácter por carácter: `3WsqUNArNSh5pYt6eTKbQ7uUJDgkPtFEA2XFvdEWpump`
5. Configurar el slippage: 10% (liquidez $1.964, consulta 28/11/2026 18:43 UTC)
6. Verificar el contrato en Solscan (https://solscan.io/token/3WsqUNArNSh5pYt6eTKbQ7uUJDgkPtFEA2XFvdEWpump) y el par en DexScreener (https://dexscreener.com/solana/3tFrHruefaJbj1iAH2ALyye7xe89wzQM8iX32D63bgyz); mint authority / freeze authority: revocada / revocada · holders 166 · top-10 99,71% (consulta 28/11/2026 18:43 UTC)
7. Ejecutar el swap
8. Confirmar la transacción en Solscan. Si el token no aparece en la wallet, agregarlo pegando el mint

### 1.3 Verificación previa

- Contrato en Solscan: https://solscan.io/token/3WsqUNArNSh5pYt6eTKbQ7uUJDgkPtFEA2XFvdEWpump
- Par en DexScreener: https://dexscreener.com/solana/3tFrHruefaJbj1iAH2ALyye7xe89wzQM8iX32D63bgyz
- Página del lanzamiento (pump.fun): https://pump.fun/coin/3WsqUNArNSh5pYt6eTKbQ7uUJDgkPtFEA2XFvdEWpump
- Datos para comparar: mint authority / freeze authority: revocada / revocada · holders 166 · top-10 99,71% (consulta 28/11/2026 18:43 UTC)
- [P] enlaces de swap con el par precargado: pendientes de verificación manual de Dirección (doc 24 §1.5); hasta entonces, sitio oficial + mint para pegar

---

## 📊 2. Identificación del activo

| Campo | Valor | Fuente / momento |
|---|---|---|
| Nombre / symbol | Zerocoin / ZERO | registro de la detección (trending) |
| Mint / contrato | `3WsqUNArNSh5pYt6eTKbQ7uUJDgkPtFEA2XFvdEWpump` | registro de la detección |
| Chain / DEX / par | Solana / pumpswap / `3tFrHruefaJbj1iAH2ALyye7xe89wzQM8iX32D63bgyz` | DexScreener, al detectar (6 par(es) en la consulta 28/11/2026 18:43 UTC) |
| Deployer | `7VZEcQgbeoqV3NUHCgEa5ximV1CyaZnfmnHBuAaZyRQp` | RugCheck `creator` |
| Par creado | 27/11/2026 20:39 UTC | DexScreener `pairCreatedAt` |
| Edad del par al detectar / al alertar / ahora | 17,4 h / 17,4 h / 22,1 h | cálculo con `pairCreatedAt` |
| Mint / freeze authority | revocada / revocada | RugCheck y GoPlus, consulta 28/11/2026 18:43 UTC |
| Holders / top-10 | 166 / 99,71% | RugCheck `totalHolders` y suma de `topHolders[:10].pct`, consulta 28/11/2026 18:43 UTC |
| Holders efectivos del top-10 | 1,4 | (Σp)² / Σp² sobre el top-10 de RugCheck: 10 = los diez con el mismo peso; 1 = uno concentra todo |
| Liquidez bloqueada | pump_fun_amm 100%; orca 0%; meteoraDlmm 0% | RugCheck `markets[].lp.lpLockedPct`, consulta 28/11/2026 18:43 UTC |
| Etiquetas de RugCheck | «Low Liquidity» | RugCheck `risks[].name` (texto de la fuente), consulta 28/11/2026 18:43 UTC |
| Links | DexScreener: https://dexscreener.com/solana/3tFrHruefaJbj1iAH2ALyye7xe89wzQM8iX32D63bgyz · Solscan: https://solscan.io/token/3WsqUNArNSh5pYt6eTKbQ7uUJDgkPtFEA2XFvdEWpump · pump.fun: https://pump.fun/coin/3WsqUNArNSh5pYt6eTKbQ7uUJDgkPtFEA2XFvdEWpump · web: https://zerocoin.site · twitter: https://x.com/thezerocoinx | consulta 28/11/2026 18:43 UTC |

---

## 🧬 3. Naturaleza del activo

- **Tipo:** Memecoin (grupo a: memecoins micro-cap, doc 23) · origen: lanzada en pump.fun, migrada a pumpswap
- **Categoría / narrativa:** n/d (CoinGecko sin ficha para este contrato; sin narrativa en el registro curado)
- **Qué promete / qué representa:** sin descripción publicada (RugCheck `fileMeta.description` (metadata del token), consulta 28/11/2026 18:43 UTC)
- **Historia:**
  - Par creado el 27/11/2026 20:39 UTC (DexScreener `pairCreatedAt`).
  - Detectado el 28/11/2026 14:02 UTC, con el par a 17,4 h de creado: precio $0,000001981, mcap $1.982, liquidez $2.014.
  - Velas de 1 h de GeckoTerminal (17, desde 27/11/2026 20:00 UTC): apertura $0,00005585 · máximo $0,002470 (28/11/2026 01:00 UTC) · mínimo $0,000001370 (28/11/2026 01:00 UTC) · último cierre $0,000001905.
  - En la consulta 28/11/2026 18:43 UTC: precio $0,000001919, liquidez $1.964, FDV $1.920.

---

## 🔬 4. Método científico aplicado

**Score:** suma de componentes de `script_82.score_token`, recortada a 0–100. Registrado con el scorer **7.2.1+early-0.2**; vigente: **7.2.1**. Tabla de componentes: Anexo C del doc 24.

**Datos de entrada** (DexScreener vía script_82, al detectar: 28/11/2026 14:02 UTC):

| Dato | Valor |
|---|---|
| Precio | $0,000001981 |
| Liquidez | $2.014 |
| MCap | $1.982 |
| Volumen 24 h | $1.207.599 |
| Cambio 24 h | -95% |
| Cambio m5 / h1 | +0,8% / +0,8% |
| Volumen m5 / h1 | $2 / $2 |
| Trades m5 (compras / ventas) | 1 / 0 |
| Edad del par | 17,4 h |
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

Desglose reconstruido desde los motivos registrados; suma 100 = score registrado 100 [V].

| Componente | Condición | Valor observado | Puntos |
|---|---|---|---|
| Score del feed | score WS × 0,3 | WS 78 × 0,3 | +23,4 |
| MCap | < $50K | $1.982 | +0 |
| Volumen 24 h | ≥ $1M | $1.207.599 | +20 |
| Volumen m5/h1 | > 0,5 (par maduro) | 1,00 | +25 |
| Trades m5/h1 | > 0,5 (par maduro) | 1,00 | +20 |
| Buy pressure m5 | > 60% (par maduro) | 100% | +25 |
| Momentum | m5 > 0 y h1 > 0 (par maduro) | m5 +0,8% · h1 +0,8% | +20 |
| Liquidez | < $20K | $2.014 | +0 |
| Cambio 24 h | ≤ −30% | -95% | -5 |
| **Total** | recortado a 0–100 |  | **100** |

**Recalculado con el scorer vigente 7.2.1** sobre los mismos datos (reloj fijado en 2026-11-28T14:02:31+00:00, sin estado previo): **100** · motivos: WS score alto, MCap bajo, Volumen masivo, Volumen acelerado (5m/1h > 50%), Trades acelerados (5m/1h > 50%), Buy pressure >60%, Momentum corto+medio positivo, Liquidez baja, Dump 24h.

**Población** (scorer 7.2.1, 02_Analisis/shadow_v4/_accumulated.json): 114 de 47.780 tokens analizados (0,24%) quedan ≥ 56. Con score 100, este activo queda en el percentil 99,9 de esa población.
**Baseline de la primaria:** 10,5% (tasa de la población sin filtro, doc 22 §1.1).

---

## ⏱️ 6. Vigencia estimada

- **Ventana operativa:** < 48 h desde 28/11/2026 14:02 UTC, hasta 30/11/2026 14:02 UTC · vigente: quedan 43,3 h.
- **Aceleración al detectar:** cambio m5 +0,8% · h1 +0,8% · h24 -95% · volumen m5/h1 1,00 · edad del par 17,4 h.
- **Precio de entrada** (alerta): $0,000001981.
- **Consulta 28/11/2026 18:43 UTC:** $0,000001919 (-3,1% vs la entrada).
- **Métrica dual de este activo:** n/d (sin consulta de velas).
- **Duración histórica de eventos similares** (aciertos primarios del legado v7.1, n = 38 de 75 con velas, medianas): máximo +113% · mínimo posterior -99,6% · último precio a 48 h -99,5%.

---

## 📚 7. Fuentes verificables

- **Registro de la detección:** `02_Analisis/alerts/alert_3WsqUNArNSh5pYt6eTKbQ7uUJDgkPtFEA2XFvdEWpump_2026-11-28_140231.json` · blob `122ff9f6eb6b114b765b0776246e06c1993917fd` · commit `ef490d8` (2026-11-28T18:29:29Z)
- **Alerta:** `02_Analisis/alerts/_all_alerts.json`, timestamp `2026-11-28_140231`, status `active_tracking`.
- **Consultas:**
  - DexScreener (vía script_82): https://api.dexscreener.com/latest/dex/tokens/3WsqUNArNSh5pYt6eTKbQ7uUJDgkPtFEA2XFvdEWpump · registro · 28/11/2026 14:02 UTC
  - DexScreener: https://api.dexscreener.com/latest/dex/tokens/3WsqUNArNSh5pYt6eTKbQ7uUJDgkPtFEA2XFvdEWpump · HTTP 200 · 28/11/2026 18:43 UTC
  - RugCheck: https://api.rugcheck.xyz/v1/tokens/3WsqUNArNSh5pYt6eTKbQ7uUJDgkPtFEA2XFvdEWpump/report · HTTP 200 · 28/11/2026 18:43 UTC
  - GoPlus: https://api.gopluslabs.io/api/v1/solana/token_security?contract_addresses=3WsqUNArNSh5pYt6eTKbQ7uUJDgkPtFEA2XFvdEWpump · HTTP 200 · 28/11/2026 18:43 UTC
  - GeckoTerminal (velas 1 h): https://api.geckoterminal.com/api/v2/networks/solana/pools/3tFrHruefaJbj1iAH2ALyye7xe89wzQM8iX32D63bgyz/ohlcv/hour?limit=1000 · HTTP 200 · 28/11/2026 18:43 UTC
  - CoinGecko (ficha por contrato): https://api.coingecko.com/api/v3/coins/solana/contract/3WsqUNArNSh5pYt6eTKbQ7uUJDgkPtFEA2XFvdEWpump · HTTP 404 · 28/11/2026 18:43 UTC
  - Binance (data-api): https://data-api.binance.vision/api/v3/exchangeInfo?symbol=ZEROUSDT · HTTP 400 · 28/11/2026 18:43 UTC
  - Coinbase (API pública): https://api.exchange.coinbase.com/products/ZERO-USD · HTTP 404 · 28/11/2026 18:43 UTC
- **Consistencia entre fuentes** (diferencia relativa):
  - Liquidez DexScreener vs RugCheck: $1.964 vs $2.074 → 5,28%
  - Precio DexScreener vs último cierre 1 h de GeckoTerminal: $0,000001919 vs $0,000001905 → 0,73%
- **Auditar el score** (desde la raíz del repo; reloj fijado en el momento de la detección):

  ```bash
  python -c "import json,importlib.util as u;from unittest import mock;s=u.spec_from_file_location('s82','04_Config/scripts/script_82_final_detection.py');m=u.module_from_spec(s);s.loader.exec_module(m);d=json.load(open('02_Analisis/alerts/alert_3WsqUNArNSh5pYt6eTKbQ7uUJDgkPtFEA2XFvdEWpump_2026-11-28_140231.json',encoding='utf-8'));d=d.get('3WsqUNArNSh5pYt6eTKbQ7uUJDgkPtFEA2XFvdEWpump',d);p=mock.patch('time.time',return_value=1795874551);p.start();print(m.SCORING_VERSION,m.score_token(d['token'],d.get('dexscreener')))"
  ```

- **Regenerar este dossier:** `python 04_Config/scripts/script_113_dossier_builder.py --mint 3WsqUNArNSh5pYt6eTKbQ7uUJDgkPtFEA2XFvdEWpump --chain solana --stdout`
- **Métrica dual de todas las alertas en sombra:** `python 04_Config/scripts/monitor_shadow.py`
- **Dossier:** versión 1.0 · armado 28/11/2026 18:43 UTC · modo live · huella de los datos de entrada (SHA-256 de `inputs` del .json): `000f79972bf65dfd…`
