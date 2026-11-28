# The Bruhvengers (BRUH) — dossier

🎴 Memecoin en Solana (lanzada en pump.fun, migrada a pumpswap) · precio $0,01235 · liquidez $280.403 · mcap $12.236.816 (al detectar)  
Detectado el 28/11/2026 18:43 UTC por: WS score alto, MCap > $1M, Volumen masivo (score 66, scorer 7.2.1)  
Cómo adquirirlo: Phantom → Jupiter · slippage 3%  
Ventana de la señal: hasta el 30/11/2026 18:43 UTC (< 48 h) · vigente: quedan 48,0 h  
Material educativo y documentación del método. No es asesoría financiera.  

---

## 🛒 1. Cómo adquirir BRUH

Estudio de cómo se adquiere BRUH, con los datos de su par.

**Ruta en Solana:** Phantom (https://phantom.app) o Solflare (https://solflare.com) → fondear con SOL o USDC → Jupiter (https://jup.ag) · alternativas: Raydium (https://raydium.io), Orca (https://www.orca.so)

La liquidez principal está en **pumpswap**; un agregador como Jupiter enruta la orden hacia ese pool.

Ruta por exchange centralizado: no cotiza en Binance ni en Coinbase (consulta 28/11/2026 18:44 UTC; CoinGecko sin ficha para este contrato).

### 1.1 Estudio de liquidez del par

| Momento | Pool principal | Liquidez (L) | Slippage sugerido | Impacto $100 | Impacto $1.000 | Impacto $10.000 | Orden con prima 1% | Orden con prima 3% |
|---|---|---|---|---|---|---|---|---|
| al detectar · 28/11/2026 18:43 UTC | pumpswap `EhPzeSd…NYiv` | $280.403 | 3% | 0,071% | 0,713% | 7,133% | $1.402 | $4.206 |
| consulta 28/11/2026 18:43 UTC | pumpswap `EhPzeSd…NYiv` | $282.012 | 3% | 0,071% | 0,709% | 7,092% | $1.410 | $4.230 |

Modelo: pool de producto constante sin comisiones, con la mitad de L del lado cotizado. La prima del precio promedio de ejecución sobre el spot es **2Δ/L**; el tamaño con prima x es **Δ = x·L/2**. Un agregador puede repartir la orden entre pools. Sin L conocida (bonding curve), el monto exacto lo muestra el DEX. Slippage por tramo de L [H, doc 24 §1.2].

### 1.2 Pasos

1. Instalar la wallet: Phantom (https://phantom.app) o Solflare (https://solflare.com)
2. Fondearla con SOL o USDC, comprados en Binance, Coinbase o Kraken y enviados a la dirección de la wallet. Dejar un resto de SOL para las comisiones de red
3. Conectar la wallet a Jupiter (https://jup.ag); la liquidez principal está en pumpswap
4. Pegar el mint y verificar que coincide carácter por carácter: `PgFtGGquvnv2zEkjG2N2QPvBTBrafuExGYEqahRpump`
5. Configurar el slippage: 3% (liquidez $282.012, consulta 28/11/2026 18:43 UTC)
6. Verificar el contrato en Solscan (https://solscan.io/token/PgFtGGquvnv2zEkjG2N2QPvBTBrafuExGYEqahRpump) y el par en DexScreener (https://dexscreener.com/solana/EhPzeSdXTyMvWZ1iy5NT3LrNjY1xbC1KGqSpL1kqNYiv); mint authority / freeze authority: revocada / revocada · holders n/d · top-10 n/d (consulta 28/11/2026 18:43 UTC)
7. Ejecutar el swap
8. Confirmar la transacción en Solscan. Si el token no aparece en la wallet, agregarlo pegando el mint

### 1.3 Verificación previa

- Contrato en Solscan: https://solscan.io/token/PgFtGGquvnv2zEkjG2N2QPvBTBrafuExGYEqahRpump
- Par en DexScreener: https://dexscreener.com/solana/EhPzeSdXTyMvWZ1iy5NT3LrNjY1xbC1KGqSpL1kqNYiv
- Página del lanzamiento (pump.fun): https://pump.fun/coin/PgFtGGquvnv2zEkjG2N2QPvBTBrafuExGYEqahRpump
- Datos para comparar: mint authority / freeze authority: revocada / revocada · holders n/d · top-10 n/d (consulta 28/11/2026 18:43 UTC)
- [P] enlaces de swap con el par precargado: pendientes de verificación manual de Dirección (doc 24 §1.5); hasta entonces, sitio oficial + mint para pegar

---

## 📊 2. Identificación del activo

| Campo | Valor | Fuente / momento |
|---|---|---|
| Nombre / symbol | The Bruhvengers / BRUH | registro de la detección (trending) |
| Mint / contrato | `PgFtGGquvnv2zEkjG2N2QPvBTBrafuExGYEqahRpump` | registro de la detección |
| Chain / DEX / par | Solana / pumpswap / `EhPzeSdXTyMvWZ1iy5NT3LrNjY1xbC1KGqSpL1kqNYiv` | DexScreener, al detectar (1 par(es) en la consulta 28/11/2026 18:43 UTC) |
| Deployer | n/d | n/d (fuente: RugCheck `creator`) |
| Par creado | 07/11/2026 04:30 UTC | DexScreener `pairCreatedAt` |
| Edad del par al detectar / al alertar / ahora | 21,6 días / 21,6 días / 21,6 días | cálculo con `pairCreatedAt` |
| Mint / freeze authority | revocada / revocada | GoPlus, consulta 28/11/2026 18:43 UTC |
| Holders / top-10 | n/d / n/d | RugCheck [P: sin consulta] |
| Holders efectivos del top-10 | n/d | (Σp)² / Σp² sobre el top-10 de RugCheck: 10 = los diez con el mismo peso; 1 = uno concentra todo |
| Liquidez bloqueada | n/d | RugCheck [P] |
| Etiquetas de RugCheck | n/d | RugCheck [P] |
| Links | DexScreener: https://dexscreener.com/solana/EhPzeSdXTyMvWZ1iy5NT3LrNjY1xbC1KGqSpL1kqNYiv · Solscan: https://solscan.io/token/PgFtGGquvnv2zEkjG2N2QPvBTBrafuExGYEqahRpump · pump.fun: https://pump.fun/coin/PgFtGGquvnv2zEkjG2N2QPvBTBrafuExGYEqahRpump · web: https://bruhvengers.fun/ · twitter: https://x.com/bruhvengersfun | consulta 28/11/2026 18:43 UTC |

---

## 🧬 3. Naturaleza del activo

- **Tipo:** Memecoin (grupo a: memecoins micro-cap, doc 23) · origen: lanzada en pump.fun, migrada a pumpswap
- **Categoría / narrativa:** n/d (CoinGecko sin ficha para este contrato; sin narrativa en el registro curado)
- **Qué promete / qué representa:** sin descripción publicada (metadata sin consultar [P])
- **Historia:**
  - Par creado el 07/11/2026 04:30 UTC (DexScreener `pairCreatedAt`).
  - Detectado el 28/11/2026 18:43 UTC, con el par a 21,6 días de creado: precio $0,01235, mcap $12.236.816, liquidez $280.403.
  - Velas de 1 h de GeckoTerminal (519, desde 07/11/2026 04:00 UTC): apertura $0,0001140 · máximo $0,01531 (28/11/2026 17:00 UTC) · mínimo $0,0001136 (07/11/2026 04:00 UTC) · último cierre $0,01228.
  - En la consulta 28/11/2026 18:43 UTC: precio $0,01250, liquidez $282.012, FDV $12.377.132.

---

## 🔬 4. Método científico aplicado

**Score:** suma de componentes de `script_82.score_token`, recortada a 0–100. Registrado con el scorer **7.2.1**; vigente: **7.2.1**. Tabla de componentes: Anexo C del doc 24.

**Datos de entrada** (DexScreener vía script_82, al detectar: 28/11/2026 18:43 UTC):

| Dato | Valor |
|---|---|
| Precio | $0,01235 |
| Liquidez | $280.403 |
| MCap | $12.236.816 |
| Volumen 24 h | $2.025.527 |
| Cambio 24 h | +165% |
| Cambio m5 / h1 | -5,3% / -11,5% |
| Volumen m5 / h1 | $32.180 / $375.035 |
| Trades m5 (compras / ventas) | 69 / 56 |
| Edad del par | 21,6 días |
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

Desglose reconstruido desde los motivos registrados; suma 66 = score registrado 66 [V].

| Componente | Condición | Valor observado | Puntos |
|---|---|---|---|
| Score del feed | score WS × 0,3 | WS 73 × 0,3 | +22,0 |
| MCap | ≥ $1M | $12.236.816 | +25 |
| Volumen 24 h | ≥ $1M | $2.025.527 | +20 |
| Buy pressure m5 | > 55% (par maduro) | 55% | +15 |
| Volumen m5 | > $1K (par maduro) | $32.180 | +10 |
| Par viejo | edad > 24 h | edad 21,6 días | -50 |
| Liquidez | ≥ $100K | $280.403 | +15 |
| Cambio 24 h | ≥ +50% | +165% | +10 |
| **Total** | recortado a 0–100 |  | **66** |

**Recalculado con el scorer vigente 7.2.1** sobre los mismos datos (reloj fijado en 2026-11-28T18:43:25+00:00, sin estado previo): **66** · motivos: WS score alto, MCap > $1M, Volumen masivo, Buy pressure >55%, Volumen activo m5 (>$1K), Par >24h, no nativo pump.fun, Liquidez alta, Pump 24h.

**Población** (scorer 7.2.1, 02_Analisis/shadow_v4/_accumulated.json): 114 de 47.780 tokens analizados (0,24%) quedan ≥ 56. Con score 66, este activo queda en el percentil 99,8 de esa población.
**Baseline de la primaria:** 10,5% (tasa de la población sin filtro, doc 22 §1.1).

---

## ⏱️ 6. Vigencia estimada

- **Ventana operativa:** < 48 h desde 28/11/2026 18:43 UTC, hasta 30/11/2026 18:43 UTC · vigente: quedan 48,0 h.
- **Aceleración al detectar:** cambio m5 -5,3% · h1 -11,5% · h24 +165% · volumen m5/h1 0,09 · edad del par 21,6 días.
- **Precio de entrada** (alerta): $0,01235.
- **Consulta 28/11/2026 18:43 UTC:** $0,01250 (+1,2% vs la entrada).
- **Métrica dual de este activo:** n/d (sin consulta de velas).
- **Duración histórica de eventos similares** (aciertos primarios del legado v7.1, n = 38 de 75 con velas, medianas): máximo +113% · mínimo posterior -99,6% · último precio a 48 h -99,5%.

---

## 📚 7. Fuentes verificables

- **Registro de la detección:** `02_Analisis/alerts/alert_PgFtGGquvnv2zEkjG2N2QPvBTBrafuExGYEqahRpump_2026-11-28_184335.json` · blob `c290e08874496602dcb258c79c7dddb0b3b3c082` · commit pendiente (archivo sin commitear)
- **Archivo de la corrida:** `01_Datos_Crudos/final_detection/detection_2026-11-28_183813.json` · blob `5ba3aafdcd64efb2f5a991e5a495ce5c92497061` · commit pendiente (archivo sin commitear)
- **Alerta:** `02_Analisis/alerts/_all_alerts.json`, timestamp `2026-11-28_184335`, status `active_tracking`.
- **Consultas:**
  - DexScreener (vía script_82): https://api.dexscreener.com/latest/dex/tokens/PgFtGGquvnv2zEkjG2N2QPvBTBrafuExGYEqahRpump · registro · 28/11/2026 18:43 UTC
  - DexScreener: https://api.dexscreener.com/latest/dex/tokens/PgFtGGquvnv2zEkjG2N2QPvBTBrafuExGYEqahRpump · HTTP 200 · 28/11/2026 18:43 UTC
  - RugCheck: https://api.rugcheck.xyz/v1/tokens/PgFtGGquvnv2zEkjG2N2QPvBTBrafuExGYEqahRpump/report · error ReadTimeout · 28/11/2026 18:43 UTC
  - GoPlus: https://api.gopluslabs.io/api/v1/solana/token_security?contract_addresses=PgFtGGquvnv2zEkjG2N2QPvBTBrafuExGYEqahRpump · HTTP 200 · 28/11/2026 18:44 UTC
  - GeckoTerminal (velas 1 h): https://api.geckoterminal.com/api/v2/networks/solana/pools/EhPzeSdXTyMvWZ1iy5NT3LrNjY1xbC1KGqSpL1kqNYiv/ohlcv/hour?limit=1000 · HTTP 200 · 28/11/2026 18:44 UTC
  - CoinGecko (ficha por contrato): https://api.coingecko.com/api/v3/coins/solana/contract/PgFtGGquvnv2zEkjG2N2QPvBTBrafuExGYEqahRpump · HTTP 404 · 28/11/2026 18:44 UTC
  - Binance (data-api): https://data-api.binance.vision/api/v3/exchangeInfo?symbol=BRUHUSDT · HTTP 400 · 28/11/2026 18:44 UTC
  - Coinbase (API pública): https://api.exchange.coinbase.com/products/BRUH-USD · HTTP 404 · 28/11/2026 18:44 UTC
- **Consistencia entre fuentes** (diferencia relativa):
  - Precio DexScreener vs último cierre 1 h de GeckoTerminal: $0,01250 vs $0,01228 → 1,77%
- **Auditar el score** (desde la raíz del repo; reloj fijado en el momento de la detección):

  ```bash
  python -c "import json,importlib.util as u;from unittest import mock;s=u.spec_from_file_location('s82','04_Config/scripts/script_82_final_detection.py');m=u.module_from_spec(s);s.loader.exec_module(m);d=json.load(open('02_Analisis/alerts/alert_PgFtGGquvnv2zEkjG2N2QPvBTBrafuExGYEqahRpump_2026-11-28_184335.json',encoding='utf-8'));d=d.get('PgFtGGquvnv2zEkjG2N2QPvBTBrafuExGYEqahRpump',d);p=mock.patch('time.time',return_value=1795891405);p.start();print(m.SCORING_VERSION,m.score_token(d['token'],d.get('dexscreener')))"
  ```

- **Regenerar este dossier:** `python 04_Config/scripts/script_113_dossier_builder.py --mint PgFtGGquvnv2zEkjG2N2QPvBTBrafuExGYEqahRpump --chain solana --stdout`
- **Métrica dual de todas las alertas en sombra:** `python 04_Config/scripts/monitor_shadow.py`
- **Dossier:** versión 1.0 · armado 28/11/2026 18:44 UTC · modo live · huella de los datos de entrada (SHA-256 de `inputs` del .json): `4fd7748202978317…`
