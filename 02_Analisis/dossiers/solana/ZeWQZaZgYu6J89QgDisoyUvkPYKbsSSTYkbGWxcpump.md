# super intelligence satellites (SIS) — dossier

🎴 Memecoin en Solana (lanzada en pump.fun, migrada a pumpswap) · precio $0,002944 · liquidez $128.213 · mcap $2.944.531 (al detectar)  
Detectado el 29/11/2026 06:26 UTC por: WS score alto, MCap > $1M, Volumen masivo (score 100, scorer 7.2.1)  
Cómo adquirirlo: Phantom → Jupiter · slippage 5%  
Ventana de la señal: hasta el 01/12/2026 06:26 UTC (< 48 h) · vigente: quedan 48,0 h  
Material educativo y documentación del método. No es asesoría financiera.  

---

## 🛒 1. Cómo adquirir SIS

Estudio de cómo se adquiere SIS, con los datos de su par.

**Ruta en Solana:** Phantom (https://phantom.app) o Solflare (https://solflare.com) → fondear con SOL o USDC → Jupiter (https://jup.ag) · alternativas: Raydium (https://raydium.io), Orca (https://www.orca.so)

La liquidez principal está en **pumpswap**; un agregador como Jupiter enruta la orden hacia ese pool.

Ruta por exchange centralizado: no cotiza en Binance ni en Coinbase (consulta 29/11/2026 06:26 UTC; CoinGecko sin ficha para este contrato).

### 1.1 Estudio de liquidez del par

| Momento | Pool principal | Liquidez (L) | Slippage sugerido | Impacto $100 | Impacto $1.000 | Impacto $10.000 | Orden con prima 1% | Orden con prima 3% |
|---|---|---|---|---|---|---|---|---|
| al detectar · 29/11/2026 06:26 UTC | pumpswap `CA2YSRW…aGDn` | $128.213 | 5% | 0,156% | 1,560% | 15,599% | $641 | $1.923 |
| consulta 29/11/2026 06:26 UTC | pumpswap `CA2YSRW…aGDn` | $128.523 | 5% | 0,156% | 1,556% | 15,561% | $643 | $1.928 |

Modelo: pool de producto constante sin comisiones, con la mitad de L del lado cotizado. La prima del precio promedio de ejecución sobre el spot es **2Δ/L**; el tamaño con prima x es **Δ = x·L/2**. Un agregador puede repartir la orden entre pools. Sin L conocida (bonding curve), el monto exacto lo muestra el DEX. Slippage por tramo de L [H, doc 24 §1.2].

### 1.2 Pasos

1. Instalar la wallet: Phantom (https://phantom.app) o Solflare (https://solflare.com)
2. Fondearla con SOL o USDC, comprados en Binance, Coinbase o Kraken y enviados a la dirección de la wallet. Dejar un resto de SOL para las comisiones de red
3. Conectar la wallet a Jupiter (https://jup.ag); la liquidez principal está en pumpswap
4. Pegar el mint y verificar que coincide carácter por carácter: `ZeWQZaZgYu6J89QgDisoyUvkPYKbsSSTYkbGWxcpump`
5. Configurar el slippage: 5% (liquidez $128.523, consulta 29/11/2026 06:26 UTC)
6. Verificar el contrato en Solscan (https://solscan.io/token/ZeWQZaZgYu6J89QgDisoyUvkPYKbsSSTYkbGWxcpump) y el par en DexScreener (https://dexscreener.com/solana/CA2YSRWEPKT4ZYztwETe28fEoJLzTBefu1vFuQezaGDn); mint authority / freeze authority: revocada / revocada · holders n/d · top-10 n/d (consulta 29/11/2026 06:26 UTC)
7. Ejecutar el swap
8. Confirmar la transacción en Solscan. Si el token no aparece en la wallet, agregarlo pegando el mint

### 1.3 Verificación previa

- Contrato en Solscan: https://solscan.io/token/ZeWQZaZgYu6J89QgDisoyUvkPYKbsSSTYkbGWxcpump
- Par en DexScreener: https://dexscreener.com/solana/CA2YSRWEPKT4ZYztwETe28fEoJLzTBefu1vFuQezaGDn
- Página del lanzamiento (pump.fun): https://pump.fun/coin/ZeWQZaZgYu6J89QgDisoyUvkPYKbsSSTYkbGWxcpump
- Datos para comparar: mint authority / freeze authority: revocada / revocada · holders n/d · top-10 n/d (consulta 29/11/2026 06:26 UTC)
- [P] enlaces de swap con el par precargado: pendientes de verificación manual de Dirección (doc 24 §1.5); hasta entonces, sitio oficial + mint para pegar

---

## 📊 2. Identificación del activo

| Campo | Valor | Fuente / momento |
|---|---|---|
| Nombre / symbol | super intelligence satellites / SIS | registro de la detección (trending) |
| Mint / contrato | `ZeWQZaZgYu6J89QgDisoyUvkPYKbsSSTYkbGWxcpump` | registro de la detección |
| Chain / DEX / par | Solana / pumpswap / `CA2YSRWEPKT4ZYztwETe28fEoJLzTBefu1vFuQezaGDn` | DexScreener, al detectar (3 par(es) en la consulta 29/11/2026 06:26 UTC) |
| Deployer | n/d | n/d (fuente: RugCheck `creator`) |
| Par creado | 28/11/2026 23:04 UTC | DexScreener `pairCreatedAt` |
| Edad del par al detectar / al alertar / ahora | 7,4 h / 7,4 h / 7,4 h | cálculo con `pairCreatedAt` |
| Mint / freeze authority | revocada / revocada | GoPlus, consulta 29/11/2026 06:26 UTC |
| Holders / top-10 | n/d / n/d | RugCheck [P: sin consulta] |
| Holders efectivos del top-10 | n/d | (Σp)² / Σp² sobre el top-10 de RugCheck: 10 = los diez con el mismo peso; 1 = uno concentra todo |
| Liquidez bloqueada | n/d | RugCheck [P] |
| Etiquetas de RugCheck | n/d | RugCheck [P] |
| Links | DexScreener: https://dexscreener.com/solana/CA2YSRWEPKT4ZYztwETe28fEoJLzTBefu1vFuQezaGDn · Solscan: https://solscan.io/token/ZeWQZaZgYu6J89QgDisoyUvkPYKbsSSTYkbGWxcpump · pump.fun: https://pump.fun/coin/ZeWQZaZgYu6J89QgDisoyUvkPYKbsSSTYkbGWxcpump · web: https://sisafellites.lol/ · twitter: https://x.com/sisatellites_x | consulta 29/11/2026 06:26 UTC |

---

## 🧬 3. Naturaleza del activo

- **Tipo:** Memecoin (grupo a: memecoins micro-cap, doc 23) · origen: lanzada en pump.fun, migrada a pumpswap
- **Categoría / narrativa:** n/d (CoinGecko sin ficha para este contrato; sin narrativa en el registro curado)
- **Qué promete / qué representa:** sin descripción publicada (metadata sin consultar [P])
- **Historia:**
  - Par creado el 28/11/2026 23:04 UTC (DexScreener `pairCreatedAt`).
  - Detectado el 29/11/2026 06:26 UTC, con el par a 7,4 h de creado: precio $0,002944, mcap $2.944.531, liquidez $128.213.
  - Velas de 1 h de GeckoTerminal (8, desde 28/11/2026 23:00 UTC): apertura $0,00006477 · máximo $0,003342 (29/11/2026 01:00 UTC) · mínimo $0,00003196 (28/11/2026 23:00 UTC) · último cierre $0,002943.
  - En la consulta 29/11/2026 06:26 UTC: precio $0,002958, liquidez $128.523, FDV $2.958.609.

---

## 🔬 4. Método científico aplicado

**Score:** suma de componentes de `script_82.score_token`, recortada a 0–100. Registrado con el scorer **7.2.1**; vigente: **7.2.1**. Tabla de componentes: Anexo C del doc 24.

**Datos de entrada** (DexScreener vía script_82, al detectar: 29/11/2026 06:26 UTC):

| Dato | Valor |
|---|---|
| Precio | $0,002944 |
| Liquidez | $128.213 |
| MCap | $2.944.531 |
| Volumen 24 h | $1.899.811 |
| Cambio 24 h | +7.467% |
| Cambio m5 / h1 | -0,1% / +3,0% |
| Volumen m5 / h1 | $2.431 / $46.441 |
| Trades m5 (compras / ventas) | 179 / 96 |
| Edad del par | 7,4 h |
| Score del feed (WS) | 71 |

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
| Score del feed | score WS × 0,3 | WS 71 × 0,3 | +21,3 |
| MCap | ≥ $1M | $2.944.531 | +25 |
| Volumen 24 h | ≥ $1M | $1.899.811 | +20 |
| Buy pressure m5 | > 60% (par maduro) | 65% | +25 |
| Volumen m5 | > $1K (par maduro) | $2.431 | +10 |
| Liquidez | ≥ $100K | $128.213 | +15 |
| Cambio 24 h | ≥ +50% | +7.467% | +10 |
| Sobrecompra | cambio 24 h > 5.000% con liq/mcap ≥ 3% | +7.467% · liq/mcap 4,4% | +0 |
| **Total** | recortado a 0–100 |  | **100** |

**Recalculado con el scorer vigente 7.2.1** sobre los mismos datos (reloj fijado en 2026-11-29T06:26:04+00:00, sin estado previo): **100** · motivos: WS score alto, MCap > $1M, Volumen masivo, Buy pressure >60%, Volumen activo m5 (>$1K), Liquidez alta, Pump 24h, SOBRECOMPRA ALTA (>5,000%) + liq/mcap=4.4% >=3% (sin penalización).

**Población** (scorer 7.2.1, 02_Analisis/shadow_v4/_accumulated.json): 115 de 47.822 tokens analizados (0,24%) quedan ≥ 56. Con score 100, este activo queda en el percentil 99,9 de esa población.
**Baseline de la primaria:** 10,5% (tasa de la población sin filtro, doc 22 §1.1).

---

## ⏱️ 6. Vigencia estimada

- **Ventana operativa:** < 48 h desde 29/11/2026 06:26 UTC, hasta 01/12/2026 06:26 UTC · vigente: quedan 48,0 h.
- **Aceleración al detectar:** cambio m5 -0,1% · h1 +3,0% · h24 +7.467% · volumen m5/h1 0,05 · edad del par 7,4 h.
- **Precio de entrada** (alerta): $0,002944.
- **Consulta 29/11/2026 06:26 UTC:** $0,002958 (+0,5% vs la entrada).
- **Métrica dual de este activo:** n/d (sin consulta de velas).
- **Duración histórica de eventos similares** (aciertos primarios del legado v7.1, n = 38 de 75 con velas, medianas): máximo +113% · mínimo posterior -99,6% · último precio a 48 h -99,5%.

---

## 📚 7. Fuentes verificables

- **Registro de la detección:** `02_Analisis/alerts/alert_ZeWQZaZgYu6J89QgDisoyUvkPYKbsSSTYkbGWxcpump_2026-11-29_062617.json` · blob `bd4a9e6c768e44d8f06c00ab1d95bd01af676b4b` · commit pendiente (archivo sin commitear)
- **Archivo de la corrida:** `01_Datos_Crudos/final_detection/detection_2026-11-29_062057.json` · blob `1c450842eb5ebbe47290b5668d38eee227638056` · commit pendiente (archivo sin commitear)
- **Alerta:** `02_Analisis/alerts/_all_alerts.json`, timestamp `2026-11-29_062617`, status `active_tracking`.
- **Consultas:**
  - DexScreener (vía script_82): https://api.dexscreener.com/latest/dex/tokens/ZeWQZaZgYu6J89QgDisoyUvkPYKbsSSTYkbGWxcpump · registro · 29/11/2026 06:26 UTC
  - DexScreener: https://api.dexscreener.com/latest/dex/tokens/ZeWQZaZgYu6J89QgDisoyUvkPYKbsSSTYkbGWxcpump · HTTP 200 · 29/11/2026 06:26 UTC
  - RugCheck: https://api.rugcheck.xyz/v1/tokens/ZeWQZaZgYu6J89QgDisoyUvkPYKbsSSTYkbGWxcpump/report · HTTP 400 · 29/11/2026 06:26 UTC
  - GoPlus: https://api.gopluslabs.io/api/v1/solana/token_security?contract_addresses=ZeWQZaZgYu6J89QgDisoyUvkPYKbsSSTYkbGWxcpump · HTTP 200 · 29/11/2026 06:26 UTC
  - GeckoTerminal (velas 1 h): https://api.geckoterminal.com/api/v2/networks/solana/pools/CA2YSRWEPKT4ZYztwETe28fEoJLzTBefu1vFuQezaGDn/ohlcv/hour?limit=1000 · HTTP 200 · 29/11/2026 06:26 UTC
  - CoinGecko (ficha por contrato): https://api.coingecko.com/api/v3/coins/solana/contract/ZeWQZaZgYu6J89QgDisoyUvkPYKbsSSTYkbGWxcpump · HTTP 404 · 29/11/2026 06:26 UTC
  - Binance (data-api): https://data-api.binance.vision/api/v3/exchangeInfo?symbol=SISUSDT · HTTP 400 · 29/11/2026 06:26 UTC
  - Coinbase (API pública): https://api.exchange.coinbase.com/products/SIS-USD · HTTP 404 · 29/11/2026 06:26 UTC
- **Consistencia entre fuentes** (diferencia relativa):
  - Precio DexScreener vs último cierre 1 h de GeckoTerminal: $0,002958 vs $0,002943 → 0,52%
- **Auditar el score** (desde la raíz del repo; reloj fijado en el momento de la detección):

  ```bash
  python -c "import json,importlib.util as u;from unittest import mock;s=u.spec_from_file_location('s82','04_Config/scripts/script_82_final_detection.py');m=u.module_from_spec(s);s.loader.exec_module(m);d=json.load(open('02_Analisis/alerts/alert_ZeWQZaZgYu6J89QgDisoyUvkPYKbsSSTYkbGWxcpump_2026-11-29_062617.json',encoding='utf-8'));d=d.get('ZeWQZaZgYu6J89QgDisoyUvkPYKbsSSTYkbGWxcpump',d);p=mock.patch('time.time',return_value=1795933564);p.start();print(m.SCORING_VERSION,m.score_token(d['token'],d.get('dexscreener')))"
  ```

- **Regenerar este dossier:** `python 04_Config/scripts/script_113_dossier_builder.py --mint ZeWQZaZgYu6J89QgDisoyUvkPYKbsSSTYkbGWxcpump --chain solana --stdout`
- **Métrica dual de todas las alertas en sombra:** `python 04_Config/scripts/monitor_shadow.py`
- **Dossier:** versión 1.0 · armado 29/11/2026 06:26 UTC · modo live · huella de los datos de entrada (SHA-256 de `inputs` del .json): `838987b7a368a58c…`
