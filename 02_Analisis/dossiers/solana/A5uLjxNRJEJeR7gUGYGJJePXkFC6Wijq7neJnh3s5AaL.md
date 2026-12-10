# Quantum Pepe (QEPE) — dossier

🎴 Memecoin en Solana (lanzada en pump.fun, migrada a pumpswap) · precio $0,0007687 · liquidez $98.780 · mcap $768.756 (al detectar)  
Detectado el 10/12/2026 05:33 UTC por: WS score alto, MCap > $100K, Volumen masivo (score 88, scorer 7.2.1)  
Cómo adquirirlo: Phantom → Jupiter · slippage 5%  
Ventana de la señal: hasta el 12/12/2026 05:33 UTC (< 48 h) · vigente: quedan 48,0 h  
Material educativo y documentación del método. No es asesoría financiera.  

---

## 🛒 1. Cómo adquirir QEPE

Estudio de cómo se adquiere QEPE, con los datos de su par.

**Ruta en Solana:** Phantom (https://phantom.app) o Solflare (https://solflare.com) → fondear con SOL o USDC → Jupiter (https://jup.ag) · alternativas: Raydium (https://raydium.io), Orca (https://www.orca.so)

La liquidez principal está en **pumpswap**; un agregador como Jupiter enruta la orden hacia ese pool.

Ruta por exchange centralizado: no cotiza en Binance ni en Coinbase (consulta 10/12/2026 05:33 UTC; CoinGecko sin ficha para este contrato).

### 1.1 Estudio de liquidez del par

| Momento | Pool principal | Liquidez (L) | Slippage sugerido | Impacto $100 | Impacto $1.000 | Impacto $10.000 | Orden con prima 1% | Orden con prima 3% |
|---|---|---|---|---|---|---|---|---|
| al detectar · 10/12/2026 05:33 UTC | pumpswap `ctAdHpq…CKhG` | $98.780 | 5% | 0,202% | 2,025% | 20,247% | $494 | $1.482 |
| consulta 10/12/2026 05:33 UTC | pumpswap `ctAdHpq…CKhG` | $98.780 | 5% | 0,202% | 2,025% | 20,247% | $494 | $1.482 |

Modelo: pool de producto constante sin comisiones, con la mitad de L del lado cotizado. La prima del precio promedio de ejecución sobre el spot es **2Δ/L**; el tamaño con prima x es **Δ = x·L/2**. Un agregador puede repartir la orden entre pools. Sin L conocida (bonding curve), el monto exacto lo muestra el DEX. Slippage por tramo de L [H, doc 24 §1.2].

### 1.2 Pasos

1. Instalar la wallet: Phantom (https://phantom.app) o Solflare (https://solflare.com)
2. Fondearla con SOL o USDC, comprados en Binance, Coinbase o Kraken y enviados a la dirección de la wallet. Dejar un resto de SOL para las comisiones de red
3. Conectar la wallet a Jupiter (https://jup.ag); la liquidez principal está en pumpswap
4. Pegar el mint y verificar que coincide carácter por carácter: `A5uLjxNRJEJeR7gUGYGJJePXkFC6Wijq7neJnh3s5AaL`
5. Configurar el slippage: 5% (liquidez $98.780, consulta 10/12/2026 05:33 UTC)
6. Verificar el contrato en Solscan (https://solscan.io/token/A5uLjxNRJEJeR7gUGYGJJePXkFC6Wijq7neJnh3s5AaL) y el par en DexScreener (https://dexscreener.com/solana/ctAdHpqLb6XFdKMjhKHRnv28uP6pe3f66ABUDv7CKhG); mint authority / freeze authority: revocada / revocada · holders 10.409 · top-10 25,24% (consulta 10/12/2026 05:33 UTC)
7. Ejecutar el swap
8. Confirmar la transacción en Solscan. Si el token no aparece en la wallet, agregarlo pegando el mint

### 1.3 Verificación previa

- Contrato en Solscan: https://solscan.io/token/A5uLjxNRJEJeR7gUGYGJJePXkFC6Wijq7neJnh3s5AaL
- Par en DexScreener: https://dexscreener.com/solana/ctAdHpqLb6XFdKMjhKHRnv28uP6pe3f66ABUDv7CKhG
- Página del lanzamiento (pump.fun): https://pump.fun/coin/A5uLjxNRJEJeR7gUGYGJJePXkFC6Wijq7neJnh3s5AaL
- Datos para comparar: mint authority / freeze authority: revocada / revocada · holders 10.409 · top-10 25,24% (consulta 10/12/2026 05:33 UTC)
- [P] enlaces de swap con el par precargado: pendientes de verificación manual de Dirección (doc 24 §1.5); hasta entonces, sitio oficial + mint para pegar

---

## 📊 2. Identificación del activo

| Campo | Valor | Fuente / momento |
|---|---|---|
| Nombre / symbol | Quantum Pepe / QEPE | registro de la detección (trending) |
| Mint / contrato | `A5uLjxNRJEJeR7gUGYGJJePXkFC6Wijq7neJnh3s5AaL` | registro de la detección |
| Chain / DEX / par | Solana / pumpswap / `ctAdHpqLb6XFdKMjhKHRnv28uP6pe3f66ABUDv7CKhG` | DexScreener, al detectar (30 par(es) en la consulta 10/12/2026 05:33 UTC) |
| Deployer | `FZE77ZL6k7GhmBfwcxJSUkGAMKzCXiJ3RNcrbbRUPLJh` | RugCheck `creator` |
| Par creado | 09/12/2026 23:20 UTC | DexScreener `pairCreatedAt` |
| Edad del par al detectar / al alertar / ahora | 6,2 h / 6,2 h / 6,2 h | cálculo con `pairCreatedAt` |
| Mint / freeze authority | revocada / revocada | RugCheck y GoPlus, consulta 10/12/2026 05:33 UTC |
| Holders / top-10 | 10.409 / 25,24% | RugCheck `totalHolders` y suma de `topHolders[:10].pct`, consulta 10/12/2026 05:33 UTC |
| Holders efectivos del top-10 | 8,0 | (Σp)² / Σp² sobre el top-10 de RugCheck: 10 = los diez con el mismo peso; 1 = uno concentra todo |
| Liquidez bloqueada | pump_fun_amm 100%; meteoraDlmm 0%; meteora_damm_v2 0%; raydium_clmm 0%; orca 0%; meteora_damm_v2 0% | RugCheck `markets[].lp.lpLockedPct`, consulta 10/12/2026 05:33 UTC |
| Etiquetas de RugCheck | ninguna | RugCheck `risks[].name` (texto de la fuente), consulta 10/12/2026 05:33 UTC |
| Links | DexScreener: https://dexscreener.com/solana/ctAdHpqLb6XFdKMjhKHRnv28uP6pe3f66ABUDv7CKhG · Solscan: https://solscan.io/token/A5uLjxNRJEJeR7gUGYGJJePXkFC6Wijq7neJnh3s5AaL · pump.fun: https://pump.fun/coin/A5uLjxNRJEJeR7gUGYGJJePXkFC6Wijq7neJnh3s5AaL · web: https://mempool.shrincsnet.com/block/0000025d534e220a9497533569113a9ef7940cea608ccb89c3cfbc3ed303f52c · twitter: https://x.com/qepe_onsol?s=11&t=GxjUo2-PKtxd_pf_ZhwwiA | consulta 10/12/2026 05:33 UTC |

---

## 🧬 3. Naturaleza del activo

- **Tipo:** Memecoin (grupo a: memecoins micro-cap, doc 23) · origen: lanzada en pump.fun, migrada a pumpswap
- **Categoría / narrativa:** n/d (CoinGecko sin ficha para este contrato; sin narrativa en el registro curado)
- **Qué promete / qué representa:** sin descripción publicada (RugCheck `fileMeta.description` (metadata del token), consulta 10/12/2026 05:33 UTC)
- **Historia:**
  - Par creado el 09/12/2026 23:20 UTC (DexScreener `pairCreatedAt`).
  - Detectado el 10/12/2026 05:33 UTC, con el par a 6,2 h de creado: precio $0,0007687, mcap $768.756, liquidez $98.780.
  - Velas de 1 h de GeckoTerminal (7, desde 09/12/2026 23:00 UTC): apertura $0,00003932 · máximo $0,001377 (10/12/2026 03:00 UTC) · mínimo $0,00003676 (09/12/2026 23:00 UTC) · último cierre $0,0007963.
  - En la consulta 10/12/2026 05:33 UTC: precio $0,0007687, liquidez $98.780, FDV $768.756.

---

## 🔬 4. Método científico aplicado

**Score:** suma de componentes de `script_82.score_token`, recortada a 0–100. Registrado con el scorer **7.2.1**; vigente: **7.2.1**. Tabla de componentes: Anexo C del doc 24.

**Datos de entrada** (DexScreener vía script_82, al detectar: 10/12/2026 05:33 UTC):

| Dato | Valor |
|---|---|
| Precio | $0,0007687 |
| Liquidez | $98.780 |
| MCap | $768.756 |
| Volumen 24 h | $3.532.237 |
| Cambio 24 h | +1.738% |
| Cambio m5 / h1 | +14,6% / -14,8% |
| Volumen m5 / h1 | $23.457 / $367.087 |
| Trades m5 (compras / ventas) | 211 / 213 |
| Edad del par | 6,2 h |
| Score del feed (WS) | 80 |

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

Desglose reconstruido desde los motivos registrados; suma 88 = score registrado 88 [V].

| Componente | Condición | Valor observado | Puntos |
|---|---|---|---|
| Score del feed | score WS × 0,3 | WS 80 × 0,3 | +23,9 |
| MCap | ≥ $100K | $768.756 | +15 |
| Volumen 24 h | ≥ $1M | $3.532.237 | +20 |
| Volumen m5 | > $1K (par maduro) | $23.457 | +10 |
| Liquidez | ≥ $50K | $98.780 | +10 |
| Cambio 24 h | ≥ +50% | +1.738% | +10 |
| Sobrecompra | cambio 24 h > 500% con liq/mcap ≥ 3% | +1.738% · liq/mcap 12,8% | +0 |
| **Total** | recortado a 0–100 |  | **88** |

**Recalculado con el scorer vigente 7.2.1** sobre los mismos datos (reloj fijado en 2026-12-10T05:33:18+00:00, sin estado previo): **88** · motivos: WS score alto, MCap > $100K, Volumen masivo, Volumen activo m5 (>$1K), Liquidez decente, Pump 24h, SOBRECOMPRA MEDIA (>500%) + liq/mcap=12.8% >=3% (sin penalización).

**Población** (scorer 7.2.1, 02_Analisis/shadow_v4/_accumulated.json): 124 de 48.097 tokens analizados (0,26%) quedan ≥ 56. Con score 88, este activo queda en el percentil 99,8 de esa población.
**Baseline de la primaria:** 10,5% (tasa de la población sin filtro, doc 22 §1.1).

---

## ⏱️ 6. Vigencia estimada

- **Ventana operativa:** < 48 h desde 10/12/2026 05:33 UTC, hasta 12/12/2026 05:33 UTC · vigente: quedan 48,0 h.
- **Aceleración al detectar:** cambio m5 +14,6% · h1 -14,8% · h24 +1.738% · volumen m5/h1 0,06 · edad del par 6,2 h.
- **Precio de entrada** (alerta): $0,0007687.
- **Consulta 10/12/2026 05:33 UTC:** $0,0007687 (+0,0% vs la entrada).
- **Métrica dual de este activo:** n/d (sin consulta de velas).
- **Duración histórica de eventos similares** (aciertos primarios del legado v7.1, n = 38 de 75 con velas, medianas): máximo +113% · mínimo posterior -99,6% · último precio a 48 h -99,5%.

---

## 📚 7. Fuentes verificables

- **Registro de la detección:** `02_Analisis/alerts/alert_A5uLjxNRJEJeR7gUGYGJJePXkFC6Wijq7neJnh3s5AaL_2026-12-10_053326.json` · blob `cf8fee53458e20d10cd93f95a2c8f5021a1fbe87` · commit pendiente (archivo sin commitear)
- **Archivo de la corrida:** `01_Datos_Crudos/final_detection/detection_2026-12-10_052811.json` · blob `05cfa1da1b7aa9c2b6dcfcd96f73b1a8c8de06d0` · commit pendiente (archivo sin commitear)
- **Alerta:** `02_Analisis/alerts/_all_alerts.json`, timestamp `2026-12-10_053326`, status `active_tracking`.
- **Consultas:**
  - DexScreener (vía script_82): https://api.dexscreener.com/latest/dex/tokens/A5uLjxNRJEJeR7gUGYGJJePXkFC6Wijq7neJnh3s5AaL · registro · 10/12/2026 05:33 UTC
  - DexScreener: https://api.dexscreener.com/latest/dex/tokens/A5uLjxNRJEJeR7gUGYGJJePXkFC6Wijq7neJnh3s5AaL · HTTP 200 · 10/12/2026 05:33 UTC
  - RugCheck: https://api.rugcheck.xyz/v1/tokens/A5uLjxNRJEJeR7gUGYGJJePXkFC6Wijq7neJnh3s5AaL/report · HTTP 200 · 10/12/2026 05:33 UTC
  - GoPlus: https://api.gopluslabs.io/api/v1/solana/token_security?contract_addresses=A5uLjxNRJEJeR7gUGYGJJePXkFC6Wijq7neJnh3s5AaL · HTTP 200 · 10/12/2026 05:33 UTC
  - GeckoTerminal (velas 1 h): https://api.geckoterminal.com/api/v2/networks/solana/pools/ctAdHpqLb6XFdKMjhKHRnv28uP6pe3f66ABUDv7CKhG/ohlcv/hour?limit=1000 · HTTP 200 · 10/12/2026 05:33 UTC
  - CoinGecko (ficha por contrato): https://api.coingecko.com/api/v3/coins/solana/contract/A5uLjxNRJEJeR7gUGYGJJePXkFC6Wijq7neJnh3s5AaL · HTTP 404 · 10/12/2026 05:33 UTC
  - Binance (data-api): https://data-api.binance.vision/api/v3/exchangeInfo?symbol=QEPEUSDT · HTTP 400 · 10/12/2026 05:33 UTC
  - Coinbase (API pública): https://api.exchange.coinbase.com/products/QEPE-USD · HTTP 404 · 10/12/2026 05:33 UTC
- **Consistencia entre fuentes** (diferencia relativa):
  - Liquidez DexScreener vs RugCheck: $98.780 vs $168.819 → 41,49%
  - Precio DexScreener vs último cierre 1 h de GeckoTerminal: $0,0007687 vs $0,0007963 → 3,46%
- **Auditar el score** (desde la raíz del repo; reloj fijado en el momento de la detección):

  ```bash
  python -c "import json,importlib.util as u;from unittest import mock;s=u.spec_from_file_location('s82','04_Config/scripts/script_82_final_detection.py');m=u.module_from_spec(s);s.loader.exec_module(m);d=json.load(open('02_Analisis/alerts/alert_A5uLjxNRJEJeR7gUGYGJJePXkFC6Wijq7neJnh3s5AaL_2026-12-10_053326.json',encoding='utf-8'));d=d.get('A5uLjxNRJEJeR7gUGYGJJePXkFC6Wijq7neJnh3s5AaL',d);p=mock.patch('time.time',return_value=1796880798);p.start();print(m.SCORING_VERSION,m.score_token(d['token'],d.get('dexscreener')))"
  ```

- **Regenerar este dossier:** `python 04_Config/scripts/script_113_dossier_builder.py --mint A5uLjxNRJEJeR7gUGYGJJePXkFC6Wijq7neJnh3s5AaL --chain solana --stdout`
- **Métrica dual de todas las alertas en sombra:** `python 04_Config/scripts/monitor_shadow.py`
- **Dossier:** versión 1.0 · armado 10/12/2026 05:33 UTC · modo live · huella de los datos de entrada (SHA-256 de `inputs` del .json): `d5e3471b2bdd8255…`
