# Santa Pilly (SPILLY) — dossier

🎴 Memecoin en Solana (lanzada en pump.fun, migrada a pumpswap) · precio $0,001099 · liquidez $69.095 · mcap $1.099.373 (al detectar)  
Detectado el 22/12/2026 10:00 UTC por: WS score alto, MCap > $1M, Volumen masivo (score 100, scorer 7.2.1)  
Cómo adquirirlo: Phantom → Jupiter · slippage 5%  
Ventana de la señal: hasta el 24/12/2026 10:01 UTC (< 48 h) · vigente: quedan 48,0 h  
Material educativo y documentación del método. No es asesoría financiera.  

---

## 🛒 1. Cómo adquirir SPILLY

Estudio de cómo se adquiere SPILLY, con los datos de su par.

**Ruta en Solana:** Phantom (https://phantom.app) o Solflare (https://solflare.com) → fondear con SOL o USDC → Jupiter (https://jup.ag) · alternativas: Raydium (https://raydium.io), Orca (https://www.orca.so)

La liquidez principal está en **pumpswap**; un agregador como Jupiter enruta la orden hacia ese pool.

Ruta por exchange centralizado: no cotiza en Binance ni en Coinbase (consulta 22/12/2026 10:01 UTC; CoinGecko sin ficha para este contrato).

### 1.1 Estudio de liquidez del par

| Momento | Pool principal | Liquidez (L) | Slippage sugerido | Impacto $100 | Impacto $1.000 | Impacto $10.000 | Orden con prima 1% | Orden con prima 3% |
|---|---|---|---|---|---|---|---|---|
| al detectar · 22/12/2026 10:00 UTC | pumpswap `CpwRwkn…Ejfo` | $69.095 | 5% | 0,289% | 2,895% | 28,946% | $345 | $1.036 |
| consulta 22/12/2026 10:01 UTC | pumpswap `CpwRwkn…Ejfo` | $67.577 | 5% | 0,296% | 2,960% | 29,596% | $338 | $1.014 |

Modelo: pool de producto constante sin comisiones, con la mitad de L del lado cotizado. La prima del precio promedio de ejecución sobre el spot es **2Δ/L**; el tamaño con prima x es **Δ = x·L/2**. Un agregador puede repartir la orden entre pools. Sin L conocida (bonding curve), el monto exacto lo muestra el DEX. Slippage por tramo de L [H, doc 24 §1.2].

### 1.2 Pasos

1. Instalar la wallet: Phantom (https://phantom.app) o Solflare (https://solflare.com)
2. Fondearla con SOL o USDC, comprados en Binance, Coinbase o Kraken y enviados a la dirección de la wallet. Dejar un resto de SOL para las comisiones de red
3. Conectar la wallet a Jupiter (https://jup.ag); la liquidez principal está en pumpswap
4. Pegar el mint y verificar que coincide carácter por carácter: `47qrS2LT6Xf5EhXxxCTphJzudjp3fYzMkCAut4UApump`
5. Configurar el slippage: 5% (liquidez $67.577, consulta 22/12/2026 10:01 UTC)
6. Verificar el contrato en Solscan (https://solscan.io/token/47qrS2LT6Xf5EhXxxCTphJzudjp3fYzMkCAut4UApump) y el par en DexScreener (https://dexscreener.com/solana/CpwRwknno29U5gcuRN56yroo9FbVuEpYtLs9AcFPEjfo); mint authority / freeze authority: revocada / revocada · holders 4.809 · top-10 14,37% (consulta 22/12/2026 10:01 UTC)
7. Ejecutar el swap
8. Confirmar la transacción en Solscan. Si el token no aparece en la wallet, agregarlo pegando el mint

### 1.3 Verificación previa

- Contrato en Solscan: https://solscan.io/token/47qrS2LT6Xf5EhXxxCTphJzudjp3fYzMkCAut4UApump
- Par en DexScreener: https://dexscreener.com/solana/CpwRwknno29U5gcuRN56yroo9FbVuEpYtLs9AcFPEjfo
- Página del lanzamiento (pump.fun): https://pump.fun/coin/47qrS2LT6Xf5EhXxxCTphJzudjp3fYzMkCAut4UApump
- Datos para comparar: mint authority / freeze authority: revocada / revocada · holders 4.809 · top-10 14,37% (consulta 22/12/2026 10:01 UTC)
- [P] enlaces de swap con el par precargado: pendientes de verificación manual de Dirección (doc 24 §1.5); hasta entonces, sitio oficial + mint para pegar

---

## 📊 2. Identificación del activo

| Campo | Valor | Fuente / momento |
|---|---|---|
| Nombre / symbol | Santa Pilly / SPILLY | registro de la detección (trending) |
| Mint / contrato | `47qrS2LT6Xf5EhXxxCTphJzudjp3fYzMkCAut4UApump` | registro de la detección |
| Chain / DEX / par | Solana / pumpswap / `CpwRwknno29U5gcuRN56yroo9FbVuEpYtLs9AcFPEjfo` | DexScreener, al detectar (2 par(es) en la consulta 22/12/2026 10:01 UTC) |
| Deployer | `CznPgJz4AzXm64D3seXvHUHymkFZzK4HkDhNivfbUMRV` | RugCheck `creator` |
| Par creado | 22/12/2026 03:16 UTC | DexScreener `pairCreatedAt` |
| Edad del par al detectar / al alertar / ahora | 6,7 h / 6,8 h / 6,8 h | cálculo con `pairCreatedAt` |
| Mint / freeze authority | revocada / revocada | RugCheck y GoPlus, consulta 22/12/2026 10:01 UTC |
| Holders / top-10 | 4.809 / 14,37% | RugCheck `totalHolders` y suma de `topHolders[:10].pct`, consulta 22/12/2026 10:01 UTC |
| Holders efectivos del top-10 | 8,5 | (Σp)² / Σp² sobre el top-10 de RugCheck: 10 = los diez con el mismo peso; 1 = uno concentra todo |
| Liquidez bloqueada | pump_fun_amm 100% | RugCheck `markets[].lp.lpLockedPct`, consulta 22/12/2026 10:01 UTC |
| Etiquetas de RugCheck | ninguna | RugCheck `risks[].name` (texto de la fuente), consulta 22/12/2026 10:01 UTC |
| Links | DexScreener: https://dexscreener.com/solana/CpwRwknno29U5gcuRN56yroo9FbVuEpYtLs9AcFPEjfo · Solscan: https://solscan.io/token/47qrS2LT6Xf5EhXxxCTphJzudjp3fYzMkCAut4UApump · pump.fun: https://pump.fun/coin/47qrS2LT6Xf5EhXxxCTphJzudjp3fYzMkCAut4UApump · web: https://www.santapilly.site · twitter: https://x.com/SantaPilly · telegram: https://t.me/SantaPilly | consulta 22/12/2026 10:01 UTC |

---

## 🧬 3. Naturaleza del activo

- **Tipo:** Memecoin (grupo a: memecoins micro-cap, doc 23) · origen: lanzada en pump.fun, migrada a pumpswap
- **Categoría / narrativa:** n/d (CoinGecko sin ficha para este contrato; sin narrativa en el registro curado)
- **Qué promete / qué representa:** sin descripción publicada (RugCheck `fileMeta.description` (metadata del token), consulta 22/12/2026 10:01 UTC)
- **Historia:**
  - Par creado el 22/12/2026 03:16 UTC (DexScreener `pairCreatedAt`).
  - Detectado el 22/12/2026 10:00 UTC, con el par a 6,7 h de creado: precio $0,001099, mcap $1.099.373, liquidez $69.095.
  - Velas de 1 h de GeckoTerminal (8, desde 22/12/2026 03:00 UTC): apertura $0,00009414 · máximo $0,001707 (22/12/2026 08:00 UTC) · mínimo $0,00009251 (22/12/2026 08:00 UTC) · último cierre $0,001055.
  - En la consulta 22/12/2026 10:01 UTC: precio $0,001052, liquidez $67.577, FDV $1.052.190.

---

## 🔬 4. Método científico aplicado

**Score:** suma de componentes de `script_82.score_token`, recortada a 0–100. Registrado con el scorer **7.2.1**; vigente: **7.2.1**. Tabla de componentes: Anexo C del doc 24.

**Datos de entrada** (DexScreener vía script_82, al detectar: 22/12/2026 10:00 UTC):

| Dato | Valor |
|---|---|
| Precio | $0,001099 |
| Liquidez | $69.095 |
| MCap | $1.099.373 |
| Volumen 24 h | $1.141.875 |
| Cambio 24 h | +1.062% |
| Cambio m5 / h1 | -8,4% / -24,0% |
| Volumen m5 / h1 | $10.228 / $195.518 |
| Trades m5 (compras / ventas) | 911 / 437 |
| Edad del par | 6,7 h |
| Score del feed (WS) | 73 |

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
| Score del feed | score WS × 0,3 | WS 73 × 0,3 | +22,0 |
| MCap | ≥ $1M | $1.099.373 | +25 |
| Volumen 24 h | ≥ $1M | $1.141.875 | +20 |
| Buy pressure m5 | > 60% (par maduro) | 68% | +25 |
| Volumen m5 | > $1K (par maduro) | $10.228 | +10 |
| Liquidez | ≥ $50K | $69.095 | +10 |
| Cambio 24 h | ≥ +50% | +1.062% | +10 |
| Sobrecompra | cambio 24 h > 500% con liq/mcap ≥ 3% | +1.062% · liq/mcap 6,3% | +0 |
| **Total** | recortado a 0–100 |  | **100** |

**Recalculado con el scorer vigente 7.2.1** sobre los mismos datos (reloj fijado en 2026-12-22T10:00:43+00:00, sin estado previo): **100** · motivos: WS score alto, MCap > $1M, Volumen masivo, Buy pressure >60%, Volumen activo m5 (>$1K), Liquidez decente, Pump 24h, SOBRECOMPRA MEDIA (>500%) + liq/mcap=6.3% >=3% (sin penalización).

**Población** (scorer 7.2.1, 02_Analisis/shadow_v4/_accumulated.json): 141 de 48.720 tokens analizados (0,29%) quedan ≥ 56. Con score 100, este activo queda en el percentil 99,9 de esa población.
**Baseline de la primaria:** 10,5% (tasa de la población sin filtro, doc 22 §1.1).

---

## ⏱️ 6. Vigencia estimada

- **Ventana operativa:** < 48 h desde 22/12/2026 10:01 UTC, hasta 24/12/2026 10:01 UTC · vigente: quedan 48,0 h.
- **Aceleración al detectar:** cambio m5 -8,4% · h1 -24,0% · h24 +1.062% · volumen m5/h1 0,05 · edad del par 6,7 h.
- **Precio de entrada** (alerta): $0,001099.
- **Consulta 22/12/2026 10:01 UTC:** $0,001052 (-4,3% vs la entrada).
- **Métrica dual de este activo:** n/d (sin consulta de velas).
- **Duración histórica de eventos similares** (aciertos primarios del legado v7.1, n = 38 de 75 con velas, medianas): máximo +113% · mínimo posterior -99,6% · último precio a 48 h -99,5%.

---

## 📚 7. Fuentes verificables

- **Registro de la detección:** `02_Analisis/alerts/alert_47qrS2LT6Xf5EhXxxCTphJzudjp3fYzMkCAut4UApump_2026-12-22_100111.json` · blob `69b2e940dada223a233d7c7a6a6fbc5dd343bbf9` · commit pendiente (archivo sin commitear)
- **Archivo de la corrida:** `01_Datos_Crudos/final_detection/detection_2026-12-22_095538.json` · blob `00395c87cb5202f2dce014e3a783fe681fae7f6d` · commit pendiente (archivo sin commitear)
- **Alerta:** `02_Analisis/alerts/_all_alerts.json`, timestamp `2026-12-22_100111`, status `active_tracking`.
- **Consultas:**
  - DexScreener (vía script_82): https://api.dexscreener.com/latest/dex/tokens/47qrS2LT6Xf5EhXxxCTphJzudjp3fYzMkCAut4UApump · registro · 22/12/2026 10:00 UTC
  - DexScreener: https://api.dexscreener.com/latest/dex/tokens/47qrS2LT6Xf5EhXxxCTphJzudjp3fYzMkCAut4UApump · HTTP 200 · 22/12/2026 10:01 UTC
  - RugCheck: https://api.rugcheck.xyz/v1/tokens/47qrS2LT6Xf5EhXxxCTphJzudjp3fYzMkCAut4UApump/report · HTTP 200 · 22/12/2026 10:01 UTC
  - GoPlus: https://api.gopluslabs.io/api/v1/solana/token_security?contract_addresses=47qrS2LT6Xf5EhXxxCTphJzudjp3fYzMkCAut4UApump · HTTP 200 · 22/12/2026 10:01 UTC
  - GeckoTerminal (velas 1 h): https://api.geckoterminal.com/api/v2/networks/solana/pools/CpwRwknno29U5gcuRN56yroo9FbVuEpYtLs9AcFPEjfo/ohlcv/hour?limit=1000 · HTTP 200 · 22/12/2026 10:01 UTC
  - CoinGecko (ficha por contrato): https://api.coingecko.com/api/v3/coins/solana/contract/47qrS2LT6Xf5EhXxxCTphJzudjp3fYzMkCAut4UApump · HTTP 404 · 22/12/2026 10:01 UTC
  - Binance (data-api): https://data-api.binance.vision/api/v3/exchangeInfo?symbol=SPILLYUSDT · HTTP 400 · 22/12/2026 10:01 UTC
  - Coinbase (API pública): https://api.exchange.coinbase.com/products/SPILLY-USD · HTTP 404 · 22/12/2026 10:01 UTC
- **Consistencia entre fuentes** (diferencia relativa):
  - Liquidez DexScreener vs RugCheck: $67.577 vs $67.476 → 0,15%
  - Precio DexScreener vs último cierre 1 h de GeckoTerminal: $0,001052 vs $0,001055 → 0,26%
- **Auditar el score** (desde la raíz del repo; reloj fijado en el momento de la detección):

  ```bash
  python -c "import json,importlib.util as u;from unittest import mock;s=u.spec_from_file_location('s82','04_Config/scripts/script_82_final_detection.py');m=u.module_from_spec(s);s.loader.exec_module(m);d=json.load(open('02_Analisis/alerts/alert_47qrS2LT6Xf5EhXxxCTphJzudjp3fYzMkCAut4UApump_2026-12-22_100111.json',encoding='utf-8'));d=d.get('47qrS2LT6Xf5EhXxxCTphJzudjp3fYzMkCAut4UApump',d);p=mock.patch('time.time',return_value=1797933643);p.start();print(m.SCORING_VERSION,m.score_token(d['token'],d.get('dexscreener')))"
  ```

- **Regenerar este dossier:** `python 04_Config/scripts/script_113_dossier_builder.py --mint 47qrS2LT6Xf5EhXxxCTphJzudjp3fYzMkCAut4UApump --chain solana --stdout`
- **Métrica dual de todas las alertas en sombra:** `python 04_Config/scripts/monitor_shadow.py`
- **Dossier:** versión 1.0 · armado 22/12/2026 10:01 UTC · modo live · huella de los datos de entrada (SHA-256 de `inputs` del .json): `752e4f23aaca6a8a…`
