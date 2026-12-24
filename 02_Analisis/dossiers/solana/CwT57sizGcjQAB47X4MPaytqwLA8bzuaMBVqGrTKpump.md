# Christmas (Christmas) — dossier

🎴 Memecoin en Solana (lanzada en pump.fun, migrada a pumpswap) · precio $0,000009219 · liquidez $5.396 · mcap $9.202 (al detectar)  
Detectado el 24/12/2026 09:01 UTC por: WS score alto, MCap bajo, Volumen alto (score 66, scorer 7.2.1)  
Cómo adquirirlo: Phantom → Jupiter · slippage 10%  
Ventana de la señal: hasta el 26/12/2026 09:02 UTC (< 48 h) · vigente: quedan 48,0 h  
Material educativo y documentación del método. No es asesoría financiera.  

---

## 🛒 1. Cómo adquirir Christmas

Estudio de cómo se adquiere Christmas, con los datos de su par.

**Ruta en Solana:** Phantom (https://phantom.app) o Solflare (https://solflare.com) → fondear con SOL o USDC → Jupiter (https://jup.ag) · alternativas: Raydium (https://raydium.io), Orca (https://www.orca.so)

La liquidez principal está en **pumpswap**; un agregador como Jupiter enruta la orden hacia ese pool.

Ruta por exchange centralizado: no cotiza en Binance ni en Coinbase (consulta 24/12/2026 09:02 UTC; CoinGecko sin ficha para este contrato).

### 1.1 Estudio de liquidez del par

| Momento | Pool principal | Liquidez (L) | Slippage sugerido | Impacto $100 | Impacto $1.000 | Impacto $10.000 | Orden con prima 1% | Orden con prima 3% |
|---|---|---|---|---|---|---|---|---|
| al detectar · 24/12/2026 09:01 UTC | pumpswap `4D2aWSW…PAGW` | $5.396 | 10% | 3,707% | 37,066% | 370,659% | $27 | $81 |
| consulta 24/12/2026 09:02 UTC | pumpswap `4D2aWSW…PAGW` | $5.396 | 10% | 3,707% | 37,066% | 370,659% | $27 | $81 |

Modelo: pool de producto constante sin comisiones, con la mitad de L del lado cotizado. La prima del precio promedio de ejecución sobre el spot es **2Δ/L**; el tamaño con prima x es **Δ = x·L/2**. Un agregador puede repartir la orden entre pools. Sin L conocida (bonding curve), el monto exacto lo muestra el DEX. Slippage por tramo de L [H, doc 24 §1.2].

### 1.2 Pasos

1. Instalar la wallet: Phantom (https://phantom.app) o Solflare (https://solflare.com)
2. Fondearla con SOL o USDC, comprados en Binance, Coinbase o Kraken y enviados a la dirección de la wallet. Dejar un resto de SOL para las comisiones de red
3. Conectar la wallet a Jupiter (https://jup.ag); la liquidez principal está en pumpswap
4. Pegar el mint y verificar que coincide carácter por carácter: `CwT57sizGcjQAB47X4MPaytqwLA8bzuaMBVqGrTKpump`
5. Configurar el slippage: 10% (liquidez $5.396, consulta 24/12/2026 09:02 UTC)
6. Verificar el contrato en Solscan (https://solscan.io/token/CwT57sizGcjQAB47X4MPaytqwLA8bzuaMBVqGrTKpump) y el par en DexScreener (https://dexscreener.com/solana/4D2aWSWzyGkA3SL7RnPNmwz1kqh9PHYNYQjhQNDFPAGW); mint authority / freeze authority: revocada / revocada · holders 1.709 · top-10 63,85% (consulta 24/12/2026 09:02 UTC)
7. Ejecutar el swap
8. Confirmar la transacción en Solscan. Si el token no aparece en la wallet, agregarlo pegando el mint

### 1.3 Verificación previa

- Contrato en Solscan: https://solscan.io/token/CwT57sizGcjQAB47X4MPaytqwLA8bzuaMBVqGrTKpump
- Par en DexScreener: https://dexscreener.com/solana/4D2aWSWzyGkA3SL7RnPNmwz1kqh9PHYNYQjhQNDFPAGW
- Página del lanzamiento (pump.fun): https://pump.fun/coin/CwT57sizGcjQAB47X4MPaytqwLA8bzuaMBVqGrTKpump
- Datos para comparar: mint authority / freeze authority: revocada / revocada · holders 1.709 · top-10 63,85% (consulta 24/12/2026 09:02 UTC)
- [P] enlaces de swap con el par precargado: pendientes de verificación manual de Dirección (doc 24 §1.5); hasta entonces, sitio oficial + mint para pegar

---

## 📊 2. Identificación del activo

| Campo | Valor | Fuente / momento |
|---|---|---|
| Nombre / symbol | Christmas / Christmas | registro de la detección (trending) |
| Mint / contrato | `CwT57sizGcjQAB47X4MPaytqwLA8bzuaMBVqGrTKpump` | registro de la detección |
| Chain / DEX / par | Solana / pumpswap / `4D2aWSWzyGkA3SL7RnPNmwz1kqh9PHYNYQjhQNDFPAGW` | DexScreener, al detectar (18 par(es) en la consulta 24/12/2026 09:02 UTC) |
| Deployer | `5ZuV8eqkvzYFVEKbLvGBdexL2tFv7E5BCd2HZpjqbdg` | RugCheck `creator` |
| Par creado | 24/12/2026 03:03 UTC | DexScreener `pairCreatedAt` |
| Edad del par al detectar / al alertar / ahora | 6,0 h / 6,0 h / 6,0 h | cálculo con `pairCreatedAt` |
| Mint / freeze authority | revocada / revocada | RugCheck y GoPlus, consulta 24/12/2026 09:02 UTC |
| Holders / top-10 | 1.709 / 63,85% | RugCheck `totalHolders` y suma de `topHolders[:10].pct`, consulta 24/12/2026 09:02 UTC |
| Holders efectivos del top-10 | 2,9 | (Σp)² / Σp² sobre el top-10 de RugCheck: 10 = los diez con el mismo peso; 1 = uno concentra todo |
| Liquidez bloqueada | pump_fun_amm 100% | RugCheck `markets[].lp.lpLockedPct`, consulta 24/12/2026 09:02 UTC |
| Etiquetas de RugCheck | «Creator history of rugged tokens», «Low Liquidity» | RugCheck `risks[].name` (texto de la fuente), consulta 24/12/2026 09:02 UTC |
| Links | DexScreener: https://dexscreener.com/solana/4D2aWSWzyGkA3SL7RnPNmwz1kqh9PHYNYQjhQNDFPAGW · Solscan: https://solscan.io/token/CwT57sizGcjQAB47X4MPaytqwLA8bzuaMBVqGrTKpump · pump.fun: https://pump.fun/coin/CwT57sizGcjQAB47X4MPaytqwLA8bzuaMBVqGrTKpump · twitter: https://x.com/humanevolvd/status/2135927399854301290?Ki=mCk3lPNzGSBlb8qqh30&s=46 | consulta 24/12/2026 09:02 UTC |

---

## 🧬 3. Naturaleza del activo

- **Tipo:** Memecoin (grupo a: memecoins micro-cap, doc 23) · origen: lanzada en pump.fun, migrada a pumpswap
- **Categoría / narrativa:** n/d (CoinGecko sin ficha para este contrato; sin narrativa en el registro curado)
- **Qué promete / qué representa:** sin descripción publicada (RugCheck `fileMeta.description` (metadata del token), consulta 24/12/2026 09:02 UTC)
- **Historia:**
  - Par creado el 24/12/2026 03:03 UTC (DexScreener `pairCreatedAt`).
  - Detectado el 24/12/2026 09:01 UTC, con el par a 6,0 h de creado: precio $0,000009219, mcap $9.202, liquidez $5.396.
  - Velas de 1 h de GeckoTerminal (7, desde 24/12/2026 03:00 UTC): apertura $0,00002432 · máximo $0,00007133 (24/12/2026 03:00 UTC) · mínimo $0,000003283 (24/12/2026 05:00 UTC) · último cierre $0,000009237.
  - En la consulta 24/12/2026 09:02 UTC: precio $0,000009219, liquidez $5.396, FDV $9.202.

---

## 🔬 4. Método científico aplicado

**Score:** suma de componentes de `script_82.score_token`, recortada a 0–100. Registrado con el scorer **7.2.1**; vigente: **7.2.1**. Tabla de componentes: Anexo C del doc 24.

**Datos de entrada** (DexScreener vía script_82, al detectar: 24/12/2026 09:01 UTC):

| Dato | Valor |
|---|---|
| Precio | $0,000009219 |
| Liquidez | $5.396 |
| MCap | $9.202 |
| Volumen 24 h | $240.099 |
| Cambio 24 h | -62% |
| Cambio m5 / h1 | +8,1% / +36,6% |
| Volumen m5 / h1 | $164 / $4.267 |
| Trades m5 (compras / ventas) | 8 / 6 |
| Edad del par | 6,0 h |
| Score del feed (WS) | 70 |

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

Desglose reconstruido desde los motivos registrados; suma 66 = score registrado 66 [V].

| Componente | Condición | Valor observado | Puntos |
|---|---|---|---|
| Score del feed | score WS × 0,3 | WS 70 × 0,3 | +21,0 |
| MCap | < $50K | $9.202 | +0 |
| Volumen 24 h | ≥ $100K | $240.099 | +15 |
| Buy pressure m5 | > 55% (par maduro) | 57% | +15 |
| Momentum | m5 > 0 y h1 > 0 (par maduro) | m5 +8,1% · h1 +36,6% | +20 |
| Liquidez | < $20K | $5.396 | +0 |
| Cambio 24 h | ≤ −30% | -62% | -5 |
| **Total** | recortado a 0–100 |  | **66** |

**Recalculado con el scorer vigente 7.2.1** sobre los mismos datos (reloj fijado en 2026-12-24T09:01:24+00:00, sin estado previo): **66** · motivos: WS score alto, MCap bajo, Volumen alto, Buy pressure >55%, Momentum corto+medio positivo, Liquidez baja, Dump 24h.

**Población** (scorer 7.2.1, 02_Analisis/shadow_v4/_accumulated.json): 142 de 48.869 tokens analizados (0,29%) quedan ≥ 56. Con score 66, este activo queda en el percentil 99,8 de esa población.
**Baseline de la primaria:** 10,5% (tasa de la población sin filtro, doc 22 §1.1).

---

## ⏱️ 6. Vigencia estimada

- **Ventana operativa:** < 48 h desde 24/12/2026 09:02 UTC, hasta 26/12/2026 09:02 UTC · vigente: quedan 48,0 h.
- **Aceleración al detectar:** cambio m5 +8,1% · h1 +36,6% · h24 -62% · volumen m5/h1 0,04 · edad del par 6,0 h.
- **Precio de entrada** (alerta): $0,000009219.
- **Consulta 24/12/2026 09:02 UTC:** $0,000009219 (+0,0% vs la entrada).
- **Métrica dual de este activo:** n/d (sin consulta de velas).
- **Duración histórica de eventos similares** (aciertos primarios del legado v7.1, n = 38 de 75 con velas, medianas): máximo +113% · mínimo posterior -99,6% · último precio a 48 h -99,5%.

---

## 📚 7. Fuentes verificables

- **Registro de la detección:** `02_Analisis/alerts/alert_CwT57sizGcjQAB47X4MPaytqwLA8bzuaMBVqGrTKpump_2026-12-24_090207.json` · blob `f7c479d1f0a19f53670ab844b7aa9db75a586c67` · commit pendiente (archivo sin commitear)
- **Archivo de la corrida:** `01_Datos_Crudos/final_detection/detection_2026-12-24_085621.json` · blob `3e6e1abb0c5a9c993869d0c86232aea11f37306c` · commit pendiente (archivo sin commitear)
- **Alerta:** `02_Analisis/alerts/_all_alerts.json`, timestamp `2026-12-24_090207`, status `active_tracking`.
- **Consultas:**
  - DexScreener (vía script_82): https://api.dexscreener.com/latest/dex/tokens/CwT57sizGcjQAB47X4MPaytqwLA8bzuaMBVqGrTKpump · registro · 24/12/2026 09:01 UTC
  - DexScreener: https://api.dexscreener.com/latest/dex/tokens/CwT57sizGcjQAB47X4MPaytqwLA8bzuaMBVqGrTKpump · HTTP 200 · 24/12/2026 09:02 UTC
  - RugCheck: https://api.rugcheck.xyz/v1/tokens/CwT57sizGcjQAB47X4MPaytqwLA8bzuaMBVqGrTKpump/report · HTTP 200 · 24/12/2026 09:02 UTC
  - GoPlus: https://api.gopluslabs.io/api/v1/solana/token_security?contract_addresses=CwT57sizGcjQAB47X4MPaytqwLA8bzuaMBVqGrTKpump · HTTP 200 · 24/12/2026 09:02 UTC
  - GeckoTerminal (velas 1 h): https://api.geckoterminal.com/api/v2/networks/solana/pools/4D2aWSWzyGkA3SL7RnPNmwz1kqh9PHYNYQjhQNDFPAGW/ohlcv/hour?limit=1000 · HTTP 200 · 24/12/2026 09:02 UTC
  - CoinGecko (ficha por contrato): https://api.coingecko.com/api/v3/coins/solana/contract/CwT57sizGcjQAB47X4MPaytqwLA8bzuaMBVqGrTKpump · HTTP 404 · 24/12/2026 09:02 UTC
  - Binance (data-api): https://data-api.binance.vision/api/v3/exchangeInfo?symbol=CHRISTMASUSDT · HTTP 400 · 24/12/2026 09:02 UTC
  - Coinbase (API pública): https://api.exchange.coinbase.com/products/CHRISTMAS-USD · HTTP 404 · 24/12/2026 09:02 UTC
- **Consistencia entre fuentes** (diferencia relativa):
  - Liquidez DexScreener vs RugCheck: $5.396 vs $5.398 → 0,05%
  - Precio DexScreener vs último cierre 1 h de GeckoTerminal: $0,000009219 vs $0,000009237 → 0,20%
- **Auditar el score** (desde la raíz del repo; reloj fijado en el momento de la detección):

  ```bash
  python -c "import json,importlib.util as u;from unittest import mock;s=u.spec_from_file_location('s82','04_Config/scripts/script_82_final_detection.py');m=u.module_from_spec(s);s.loader.exec_module(m);d=json.load(open('02_Analisis/alerts/alert_CwT57sizGcjQAB47X4MPaytqwLA8bzuaMBVqGrTKpump_2026-12-24_090207.json',encoding='utf-8'));d=d.get('CwT57sizGcjQAB47X4MPaytqwLA8bzuaMBVqGrTKpump',d);p=mock.patch('time.time',return_value=1798102884);p.start();print(m.SCORING_VERSION,m.score_token(d['token'],d.get('dexscreener')))"
  ```

- **Regenerar este dossier:** `python 04_Config/scripts/script_113_dossier_builder.py --mint CwT57sizGcjQAB47X4MPaytqwLA8bzuaMBVqGrTKpump --chain solana --stdout`
- **Métrica dual de todas las alertas en sombra:** `python 04_Config/scripts/monitor_shadow.py`
- **Dossier:** versión 1.0 · armado 24/12/2026 09:02 UTC · modo live · huella de los datos de entrada (SHA-256 de `inputs` del .json): `d12387f0d5fbb5e7…`
