# GPT Astra 6.3 (ASSTRA) — dossier

🎴 Memecoin en Solana (lanzada en pump.fun, migrada a pumpswap) · precio $0,0007320 · liquidez $95.262 · mcap $731.590 (al detectar)  
Detectado el 17/12/2026 02:51 UTC por: WS score muy alto, MCap > $100K, Volumen masivo (score 100, scorer 7.2.1)  
Cómo adquirirlo: Phantom → Jupiter · slippage 5%  
Ventana de la señal: hasta el 19/12/2026 02:52 UTC (< 48 h) · vigente: quedan 48,0 h  
Material educativo y documentación del método. No es asesoría financiera.  

---

## 🛒 1. Cómo adquirir ASSTRA

Estudio de cómo se adquiere ASSTRA, con los datos de su par.

**Ruta en Solana:** Phantom (https://phantom.app) o Solflare (https://solflare.com) → fondear con SOL o USDC → Jupiter (https://jup.ag) · alternativas: Raydium (https://raydium.io), Orca (https://www.orca.so)

La liquidez principal está en **pumpswap**; un agregador como Jupiter enruta la orden hacia ese pool.

Ruta por exchange centralizado: no cotiza en Binance ni en Coinbase (consulta 17/12/2026 02:52 UTC; CoinGecko sin ficha para este contrato).

### 1.1 Estudio de liquidez del par

| Momento | Pool principal | Liquidez (L) | Slippage sugerido | Impacto $100 | Impacto $1.000 | Impacto $10.000 | Orden con prima 1% | Orden con prima 3% |
|---|---|---|---|---|---|---|---|---|
| al detectar · 17/12/2026 02:51 UTC | pumpswap `4sJTpNb…R2Mi` | $95.262 | 5% | 0,210% | 2,099% | 20,995% | $476 | $1.429 |
| consulta 17/12/2026 02:52 UTC | pumpswap `4sJTpNb…R2Mi` | $94.799 | 5% | 0,211% | 2,110% | 21,097% | $474 | $1.422 |

Modelo: pool de producto constante sin comisiones, con la mitad de L del lado cotizado. La prima del precio promedio de ejecución sobre el spot es **2Δ/L**; el tamaño con prima x es **Δ = x·L/2**. Un agregador puede repartir la orden entre pools. Sin L conocida (bonding curve), el monto exacto lo muestra el DEX. Slippage por tramo de L [H, doc 24 §1.2].

### 1.2 Pasos

1. Instalar la wallet: Phantom (https://phantom.app) o Solflare (https://solflare.com)
2. Fondearla con SOL o USDC, comprados en Binance, Coinbase o Kraken y enviados a la dirección de la wallet. Dejar un resto de SOL para las comisiones de red
3. Conectar la wallet a Jupiter (https://jup.ag); la liquidez principal está en pumpswap
4. Pegar el mint y verificar que coincide carácter por carácter: `9XoRJNkmc5zQ1BvZdQU8jMTj2UA6uYJmH728AYTopump`
5. Configurar el slippage: 5% (liquidez $94.799, consulta 17/12/2026 02:52 UTC)
6. Verificar el contrato en Solscan (https://solscan.io/token/9XoRJNkmc5zQ1BvZdQU8jMTj2UA6uYJmH728AYTopump) y el par en DexScreener (https://dexscreener.com/solana/4sJTpNb8yQthAaq3ixM3fxohG71kytBB6BF1nrwLR2Mi); mint authority / freeze authority: revocada / revocada · holders 6.978 · top-10 18,59% (consulta 17/12/2026 02:52 UTC)
7. Ejecutar el swap
8. Confirmar la transacción en Solscan. Si el token no aparece en la wallet, agregarlo pegando el mint

### 1.3 Verificación previa

- Contrato en Solscan: https://solscan.io/token/9XoRJNkmc5zQ1BvZdQU8jMTj2UA6uYJmH728AYTopump
- Par en DexScreener: https://dexscreener.com/solana/4sJTpNb8yQthAaq3ixM3fxohG71kytBB6BF1nrwLR2Mi
- Página del lanzamiento (pump.fun): https://pump.fun/coin/9XoRJNkmc5zQ1BvZdQU8jMTj2UA6uYJmH728AYTopump
- Datos para comparar: mint authority / freeze authority: revocada / revocada · holders 6.978 · top-10 18,59% (consulta 17/12/2026 02:52 UTC)
- [P] enlaces de swap con el par precargado: pendientes de verificación manual de Dirección (doc 24 §1.5); hasta entonces, sitio oficial + mint para pegar

---

## 📊 2. Identificación del activo

| Campo | Valor | Fuente / momento |
|---|---|---|
| Nombre / symbol | GPT Astra 6.3 / ASSTRA | registro de la detección (trending) |
| Mint / contrato | `9XoRJNkmc5zQ1BvZdQU8jMTj2UA6uYJmH728AYTopump` | registro de la detección |
| Chain / DEX / par | Solana / pumpswap / `4sJTpNb8yQthAaq3ixM3fxohG71kytBB6BF1nrwLR2Mi` | DexScreener, al detectar (5 par(es) en la consulta 17/12/2026 02:52 UTC) |
| Deployer | `Fyod7DTnRkNALxUDJAdMpKDxHs2CU32bRqv2GRNnRUWE` | RugCheck `creator` |
| Par creado | 16/12/2026 19:46 UTC | DexScreener `pairCreatedAt` |
| Edad del par al detectar / al alertar / ahora | 7,1 h / 7,1 h / 7,1 h | cálculo con `pairCreatedAt` |
| Mint / freeze authority | revocada / revocada | RugCheck y GoPlus, consulta 17/12/2026 02:52 UTC |
| Holders / top-10 | 6.978 / 18,59% | RugCheck `totalHolders` y suma de `topHolders[:10].pct`, consulta 17/12/2026 02:52 UTC |
| Holders efectivos del top-10 | 5,4 | (Σp)² / Σp² sobre el top-10 de RugCheck: 10 = los diez con el mismo peso; 1 = uno concentra todo |
| Liquidez bloqueada | pump_fun_amm 59% | RugCheck `markets[].lp.lpLockedPct`, consulta 17/12/2026 02:52 UTC |
| Etiquetas de RugCheck | «Low amount of LP Providers» | RugCheck `risks[].name` (texto de la fuente), consulta 17/12/2026 02:52 UTC |
| Links | DexScreener: https://dexscreener.com/solana/4sJTpNb8yQthAaq3ixM3fxohG71kytBB6BF1nrwLR2Mi · Solscan: https://solscan.io/token/9XoRJNkmc5zQ1BvZdQU8jMTj2UA6uYJmH728AYTopump · pump.fun: https://pump.fun/coin/9XoRJNkmc5zQ1BvZdQU8jMTj2UA6uYJmH728AYTopump · web: https://asstra.fun · twitter: https://x.com/AsstraMeme | consulta 17/12/2026 02:52 UTC |

---

## 🧬 3. Naturaleza del activo

- **Tipo:** Memecoin (grupo a: memecoins micro-cap, doc 23) · origen: lanzada en pump.fun, migrada a pumpswap
- **Categoría / narrativa:** n/d (CoinGecko sin ficha para este contrato; sin narrativa en el registro curado)
- **Qué promete / qué representa:** sin descripción publicada (RugCheck `fileMeta.description` (metadata del token), consulta 17/12/2026 02:52 UTC)
- **Historia:**
  - Par creado el 16/12/2026 19:46 UTC (DexScreener `pairCreatedAt`).
  - Detectado el 17/12/2026 02:51 UTC, con el par a 7,1 h de creado: precio $0,0007320, mcap $731.590, liquidez $95.262.
  - Velas de 1 h de GeckoTerminal (8, desde 16/12/2026 19:00 UTC): apertura $0,00002983 · máximo $0,001026 (17/12/2026 02:00 UTC) · mínimo $0,00002637 (16/12/2026 19:00 UTC) · último cierre $0,0007230.
  - En la consulta 17/12/2026 02:52 UTC: precio $0,0007249, liquidez $94.799, FDV $724.556.

---

## 🔬 4. Método científico aplicado

**Score:** suma de componentes de `script_82.score_token`, recortada a 0–100. Registrado con el scorer **7.2.1**; vigente: **7.2.1**. Tabla de componentes: Anexo C del doc 24.

**Datos de entrada** (DexScreener vía script_82, al detectar: 17/12/2026 02:51 UTC):

| Dato | Valor |
|---|---|
| Precio | $0,0007320 |
| Liquidez | $95.262 |
| MCap | $731.590 |
| Volumen 24 h | $1.817.345 |
| Cambio 24 h | +2.340% |
| Cambio m5 / h1 | +3,9% / +89,1% |
| Volumen m5 / h1 | $9.595 / $819.426 |
| Trades m5 (compras / ventas) | 667 / 311 |
| Edad del par | 7,1 h |
| Score del feed (WS) | 82 |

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
| Score del feed | score WS × 0,3 | WS 82 × 0,3 | +24,5 |
| MCap | ≥ $100K | $731.590 | +15 |
| Volumen 24 h | ≥ $1M | $1.817.345 | +20 |
| Buy pressure m5 | > 60% (par maduro) | 68% | +25 |
| Momentum | m5 > 0 y h1 > 0 (par maduro) | m5 +3,9% · h1 +89,1% | +20 |
| Volumen m5 | > $1K (par maduro) | $9.595 | +10 |
| Liquidez | ≥ $50K | $95.262 | +10 |
| Cambio 24 h | ≥ +50% | +2.340% | +10 |
| Sobrecompra | cambio 24 h > 500% con liq/mcap ≥ 3% | +2.340% · liq/mcap 13,0% | +0 |
| **Total** | recortado a 0–100 |  | **100** |

**Recalculado con el scorer vigente 7.2.1** sobre los mismos datos (reloj fijado en 2026-12-17T02:51:44+00:00, sin estado previo): **100** · motivos: WS score muy alto, MCap > $100K, Volumen masivo, Buy pressure >60%, Momentum corto+medio positivo, Volumen activo m5 (>$1K), Liquidez decente, Pump 24h, SOBRECOMPRA MEDIA (>500%) + liq/mcap=13.0% >=3% (sin penalización).

**Población** (scorer 7.2.1, 02_Analisis/shadow_v4/_accumulated.json): 128 de 48.267 tokens analizados (0,27%) quedan ≥ 56. Con score 100, este activo queda en el percentil 99,9 de esa población.
**Baseline de la primaria:** 10,5% (tasa de la población sin filtro, doc 22 §1.1).

---

## ⏱️ 6. Vigencia estimada

- **Ventana operativa:** < 48 h desde 17/12/2026 02:52 UTC, hasta 19/12/2026 02:52 UTC · vigente: quedan 48,0 h.
- **Aceleración al detectar:** cambio m5 +3,9% · h1 +89,1% · h24 +2.340% · volumen m5/h1 0,01 · edad del par 7,1 h.
- **Precio de entrada** (alerta): $0,0007320.
- **Consulta 17/12/2026 02:52 UTC:** $0,0007249 (-1,0% vs la entrada).
- **Métrica dual de este activo:** n/d (sin consulta de velas).
- **Duración histórica de eventos similares** (aciertos primarios del legado v7.1, n = 38 de 75 con velas, medianas): máximo +113% · mínimo posterior -99,6% · último precio a 48 h -99,5%.

---

## 📚 7. Fuentes verificables

- **Registro de la detección:** `02_Analisis/alerts/alert_9XoRJNkmc5zQ1BvZdQU8jMTj2UA6uYJmH728AYTopump_2026-12-17_025200.json` · blob `4add215a1bb4e662a3a17d1a7c437f85680dc22c` · commit pendiente (archivo sin commitear)
- **Archivo de la corrida:** `01_Datos_Crudos/final_detection/detection_2026-12-17_024637.json` · blob `d6d0721c58bf5cd63d8c29cd10e557c9562d065f` · commit pendiente (archivo sin commitear)
- **Alerta:** `02_Analisis/alerts/_all_alerts.json`, timestamp `2026-12-17_025200`, status `active_tracking`.
- **Consultas:**
  - DexScreener (vía script_82): https://api.dexscreener.com/latest/dex/tokens/9XoRJNkmc5zQ1BvZdQU8jMTj2UA6uYJmH728AYTopump · registro · 17/12/2026 02:51 UTC
  - DexScreener: https://api.dexscreener.com/latest/dex/tokens/9XoRJNkmc5zQ1BvZdQU8jMTj2UA6uYJmH728AYTopump · HTTP 200 · 17/12/2026 02:52 UTC
  - RugCheck: https://api.rugcheck.xyz/v1/tokens/9XoRJNkmc5zQ1BvZdQU8jMTj2UA6uYJmH728AYTopump/report · HTTP 200 · 17/12/2026 02:52 UTC
  - GoPlus: https://api.gopluslabs.io/api/v1/solana/token_security?contract_addresses=9XoRJNkmc5zQ1BvZdQU8jMTj2UA6uYJmH728AYTopump · HTTP 200 · 17/12/2026 02:52 UTC
  - GeckoTerminal (velas 1 h): https://api.geckoterminal.com/api/v2/networks/solana/pools/4sJTpNb8yQthAaq3ixM3fxohG71kytBB6BF1nrwLR2Mi/ohlcv/hour?limit=1000 · HTTP 200 · 17/12/2026 02:52 UTC
  - CoinGecko (ficha por contrato): https://api.coingecko.com/api/v3/coins/solana/contract/9XoRJNkmc5zQ1BvZdQU8jMTj2UA6uYJmH728AYTopump · HTTP 404 · 17/12/2026 02:52 UTC
  - Binance (data-api): https://data-api.binance.vision/api/v3/exchangeInfo?symbol=ASSTRAUSDT · HTTP 400 · 17/12/2026 02:52 UTC
  - Coinbase (API pública): https://api.exchange.coinbase.com/products/ASSTRA-USD · HTTP 404 · 17/12/2026 02:52 UTC
- **Consistencia entre fuentes** (diferencia relativa):
  - Liquidez DexScreener vs RugCheck: $94.799 vs $95.444 → 0,68%
  - Precio DexScreener vs último cierre 1 h de GeckoTerminal: $0,0007249 vs $0,0007230 → 0,26%
- **Auditar el score** (desde la raíz del repo; reloj fijado en el momento de la detección):

  ```bash
  python -c "import json,importlib.util as u;from unittest import mock;s=u.spec_from_file_location('s82','04_Config/scripts/script_82_final_detection.py');m=u.module_from_spec(s);s.loader.exec_module(m);d=json.load(open('02_Analisis/alerts/alert_9XoRJNkmc5zQ1BvZdQU8jMTj2UA6uYJmH728AYTopump_2026-12-17_025200.json',encoding='utf-8'));d=d.get('9XoRJNkmc5zQ1BvZdQU8jMTj2UA6uYJmH728AYTopump',d);p=mock.patch('time.time',return_value=1797475904);p.start();print(m.SCORING_VERSION,m.score_token(d['token'],d.get('dexscreener')))"
  ```

- **Regenerar este dossier:** `python 04_Config/scripts/script_113_dossier_builder.py --mint 9XoRJNkmc5zQ1BvZdQU8jMTj2UA6uYJmH728AYTopump --chain solana --stdout`
- **Métrica dual de todas las alertas en sombra:** `python 04_Config/scripts/monitor_shadow.py`
- **Dossier:** versión 1.0 · armado 17/12/2026 02:52 UTC · modo live · huella de los datos de entrada (SHA-256 de `inputs` del .json): `8de7b32ea41ec923…`
