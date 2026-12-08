# Floki Santa (Flokimas) — dossier

🎴 Memecoin en Solana (lanzada en pump.fun, migrada a pumpswap) · precio $0,0005733 · liquidez $49.292 · mcap $573.355 (al detectar)  
Detectado el 08/12/2026 05:11 UTC por: WS score alto, MCap > $100K, Volumen alto (score 100, scorer 7.2.1)  
Cómo adquirirlo: Phantom → Jupiter · slippage 10%  
Ventana de la señal: hasta el 10/12/2026 05:11 UTC (< 48 h) · vigente: quedan 48,0 h  
Material educativo y documentación del método. No es asesoría financiera.  

---

## 🛒 1. Cómo adquirir Flokimas

Estudio de cómo se adquiere Flokimas, con los datos de su par.

**Ruta en Solana:** Phantom (https://phantom.app) o Solflare (https://solflare.com) → fondear con SOL o USDC → Jupiter (https://jup.ag) · alternativas: Raydium (https://raydium.io), Orca (https://www.orca.so)

La liquidez principal está en **pumpswap**; un agregador como Jupiter enruta la orden hacia ese pool.

Ruta por exchange centralizado: no cotiza en Binance ni en Coinbase (consulta 08/12/2026 05:11 UTC; CoinGecko sin ficha para este contrato).

### 1.1 Estudio de liquidez del par

| Momento | Pool principal | Liquidez (L) | Slippage sugerido | Impacto $100 | Impacto $1.000 | Impacto $10.000 | Orden con prima 1% | Orden con prima 3% |
|---|---|---|---|---|---|---|---|---|
| al detectar · 08/12/2026 05:11 UTC | pumpswap `NHPBcsP…G3Yp` | $49.292 | 10% | 0,406% | 4,057% | 40,574% | $246 | $739 |
| consulta 08/12/2026 05:11 UTC | pumpswap `NHPBcsP…G3Yp` | $49.292 | 10% | 0,406% | 4,057% | 40,574% | $246 | $739 |

Modelo: pool de producto constante sin comisiones, con la mitad de L del lado cotizado. La prima del precio promedio de ejecución sobre el spot es **2Δ/L**; el tamaño con prima x es **Δ = x·L/2**. Un agregador puede repartir la orden entre pools. Sin L conocida (bonding curve), el monto exacto lo muestra el DEX. Slippage por tramo de L [H, doc 24 §1.2].

### 1.2 Pasos

1. Instalar la wallet: Phantom (https://phantom.app) o Solflare (https://solflare.com)
2. Fondearla con SOL o USDC, comprados en Binance, Coinbase o Kraken y enviados a la dirección de la wallet. Dejar un resto de SOL para las comisiones de red
3. Conectar la wallet a Jupiter (https://jup.ag); la liquidez principal está en pumpswap
4. Pegar el mint y verificar que coincide carácter por carácter: `8euSAnEHb8TGUR2KiXN8jvSmKQJAMqqnJFs2TLPGpump`
5. Configurar el slippage: 10% (liquidez $49.292, consulta 08/12/2026 05:11 UTC)
6. Verificar el contrato en Solscan (https://solscan.io/token/8euSAnEHb8TGUR2KiXN8jvSmKQJAMqqnJFs2TLPGpump) y el par en DexScreener (https://dexscreener.com/solana/NHPBcsPXtqVJ9bapm9U4meaKweX86uryxyaBM1qG3Yp); mint authority / freeze authority: revocada / revocada · holders 6.212 · top-10 18,57% (consulta 08/12/2026 05:11 UTC)
7. Ejecutar el swap
8. Confirmar la transacción en Solscan. Si el token no aparece en la wallet, agregarlo pegando el mint

### 1.3 Verificación previa

- Contrato en Solscan: https://solscan.io/token/8euSAnEHb8TGUR2KiXN8jvSmKQJAMqqnJFs2TLPGpump
- Par en DexScreener: https://dexscreener.com/solana/NHPBcsPXtqVJ9bapm9U4meaKweX86uryxyaBM1qG3Yp
- Página del lanzamiento (pump.fun): https://pump.fun/coin/8euSAnEHb8TGUR2KiXN8jvSmKQJAMqqnJFs2TLPGpump
- Datos para comparar: mint authority / freeze authority: revocada / revocada · holders 6.212 · top-10 18,57% (consulta 08/12/2026 05:11 UTC)
- [P] enlaces de swap con el par precargado: pendientes de verificación manual de Dirección (doc 24 §1.5); hasta entonces, sitio oficial + mint para pegar

---

## 📊 2. Identificación del activo

| Campo | Valor | Fuente / momento |
|---|---|---|
| Nombre / symbol | Floki Santa / Flokimas | registro de la detección (trending) |
| Mint / contrato | `8euSAnEHb8TGUR2KiXN8jvSmKQJAMqqnJFs2TLPGpump` | registro de la detección |
| Chain / DEX / par | Solana / pumpswap / `NHPBcsPXtqVJ9bapm9U4meaKweX86uryxyaBM1qG3Yp` | DexScreener, al detectar (3 par(es) en la consulta 08/12/2026 05:11 UTC) |
| Deployer | `8fzQvFcdrYCMq1fFGXh3ZEqLNu2KNRtQv5D23HbdBnfD` | RugCheck `creator` |
| Par creado | 08/12/2026 02:14 UTC | DexScreener `pairCreatedAt` |
| Edad del par al detectar / al alertar / ahora | 3,0 h / 3,0 h / 3,0 h | cálculo con `pairCreatedAt` |
| Mint / freeze authority | revocada / revocada | RugCheck y GoPlus, consulta 08/12/2026 05:11 UTC |
| Holders / top-10 | 6.212 / 18,57% | RugCheck `totalHolders` y suma de `topHolders[:10].pct`, consulta 08/12/2026 05:11 UTC |
| Holders efectivos del top-10 | 8,2 | (Σp)² / Σp² sobre el top-10 de RugCheck: 10 = los diez con el mismo peso; 1 = uno concentra todo |
| Liquidez bloqueada | pump_fun_amm 100%; orca 0% | RugCheck `markets[].lp.lpLockedPct`, consulta 08/12/2026 05:11 UTC |
| Etiquetas de RugCheck | ninguna | RugCheck `risks[].name` (texto de la fuente), consulta 08/12/2026 05:11 UTC |
| Links | DexScreener: https://dexscreener.com/solana/NHPBcsPXtqVJ9bapm9U4meaKweX86uryxyaBM1qG3Yp · Solscan: https://solscan.io/token/8euSAnEHb8TGUR2KiXN8jvSmKQJAMqqnJFs2TLPGpump · pump.fun: https://pump.fun/coin/8euSAnEHb8TGUR2KiXN8jvSmKQJAMqqnJFs2TLPGpump · web: https://www.flokimassol.lol/ · twitter: https://x.com/FlokimasDog | consulta 08/12/2026 05:11 UTC |

---

## 🧬 3. Naturaleza del activo

- **Tipo:** Memecoin (grupo a: memecoins micro-cap, doc 23) · origen: lanzada en pump.fun, migrada a pumpswap
- **Categoría / narrativa:** n/d (CoinGecko sin ficha para este contrato; sin narrativa en el registro curado)
- **Qué promete / qué representa:** sin descripción publicada (RugCheck `fileMeta.description` (metadata del token), consulta 08/12/2026 05:11 UTC)
- **Historia:**
  - Par creado el 08/12/2026 02:14 UTC (DexScreener `pairCreatedAt`).
  - Detectado el 08/12/2026 05:11 UTC, con el par a 3,0 h de creado: precio $0,0005733, mcap $573.355, liquidez $49.292.
  - Velas de 1 h de GeckoTerminal (4, desde 08/12/2026 02:00 UTC): apertura $0,0001119 · máximo $0,0006566 (08/12/2026 04:00 UTC) · mínimo $0,00005225 (08/12/2026 02:00 UTC) · último cierre $0,0005725.
  - En la consulta 08/12/2026 05:11 UTC: precio $0,0005733, liquidez $49.292, FDV $573.355.

---

## 🔬 4. Método científico aplicado

**Score:** suma de componentes de `script_82.score_token`, recortada a 0–100. Registrado con el scorer **7.2.1**; vigente: **7.2.1**. Tabla de componentes: Anexo C del doc 24.

**Datos de entrada** (DexScreener vía script_82, al detectar: 08/12/2026 05:11 UTC):

| Dato | Valor |
|---|---|
| Precio | $0,0005733 |
| Liquidez | $49.292 |
| MCap | $573.355 |
| Volumen 24 h | $344.402 |
| Cambio 24 h | +991% |
| Cambio m5 / h1 | -1,8% / -1,6% |
| Volumen m5 / h1 | $1.356 / $21.576 |
| Trades m5 (compras / ventas) | 155 / 12 |
| Edad del par | 3,0 h |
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

Desglose reconstruido desde los motivos registrados; suma 100 = score registrado 100 [V].

| Componente | Condición | Valor observado | Puntos |
|---|---|---|---|
| Score del feed | score WS × 0,3 | WS 69 × 0,3 | +20,6 |
| MCap | ≥ $100K | $573.355 | +15 |
| Volumen 24 h | ≥ $100K | $344.402 | +15 |
| Buy pressure m5 | > 60% (par maduro) | 93% | +25 |
| Edge temprano | edad < 4 h (par maduro) | edad 3,0 h | +8 |
| Volumen m5 | > $1K (par maduro) | $1.356 | +10 |
| Liquidez | ≥ $20K | $49.292 | +5 |
| Cambio 24 h | ≥ +50% | +991% | +10 |
| Sobrecompra | cambio 24 h > 500% con liq/mcap ≥ 3% | +991% · liq/mcap 8,6% | +0 |
| **Total** | recortado a 0–100 |  | **100** |

**Recalculado con el scorer vigente 7.2.1** sobre los mismos datos (reloj fijado en 2026-12-08T05:11:21+00:00, sin estado previo): **100** · motivos: WS score alto, MCap > $100K, Volumen alto, Buy pressure >60%, Edge temprano (<4h), Volumen activo m5 (>$1K), Liquidez mínima, Pump 24h, SOBRECOMPRA MEDIA (>500%) + liq/mcap=8.6% >=3% (sin penalización).

**Población** (scorer 7.2.1, 02_Analisis/shadow_v4/_accumulated.json): 121 de 48.053 tokens analizados (0,25%) quedan ≥ 56. Con score 100, este activo queda en el percentil 99,9 de esa población.
**Baseline de la primaria:** 10,5% (tasa de la población sin filtro, doc 22 §1.1).

---

## ⏱️ 6. Vigencia estimada

- **Ventana operativa:** < 48 h desde 08/12/2026 05:11 UTC, hasta 10/12/2026 05:11 UTC · vigente: quedan 48,0 h.
- **Aceleración al detectar:** cambio m5 -1,8% · h1 -1,6% · h24 +991% · volumen m5/h1 0,06 · edad del par 3,0 h.
- **Precio de entrada** (alerta): $0,0005733.
- **Consulta 08/12/2026 05:11 UTC:** $0,0005733 (+0,0% vs la entrada).
- **Métrica dual de este activo:** n/d (sin consulta de velas).
- **Duración histórica de eventos similares** (aciertos primarios del legado v7.1, n = 38 de 75 con velas, medianas): máximo +113% · mínimo posterior -99,6% · último precio a 48 h -99,5%.

---

## 📚 7. Fuentes verificables

- **Registro de la detección:** `02_Analisis/alerts/alert_8euSAnEHb8TGUR2KiXN8jvSmKQJAMqqnJFs2TLPGpump_2026-12-08_051131.json` · blob `a1ce57e8313cacf2d9e24e2475f54237ba7953c5` · commit pendiente (archivo sin commitear)
- **Archivo de la corrida:** `01_Datos_Crudos/final_detection/detection_2026-12-08_050615.json` · blob `4e4a2e4e8e1f5390ffdeacdf33c35a7772a1e171` · commit pendiente (archivo sin commitear)
- **Alerta:** `02_Analisis/alerts/_all_alerts.json`, timestamp `2026-12-08_051131`, status `active_tracking`.
- **Consultas:**
  - DexScreener (vía script_82): https://api.dexscreener.com/latest/dex/tokens/8euSAnEHb8TGUR2KiXN8jvSmKQJAMqqnJFs2TLPGpump · registro · 08/12/2026 05:11 UTC
  - DexScreener: https://api.dexscreener.com/latest/dex/tokens/8euSAnEHb8TGUR2KiXN8jvSmKQJAMqqnJFs2TLPGpump · HTTP 200 · 08/12/2026 05:11 UTC
  - RugCheck: https://api.rugcheck.xyz/v1/tokens/8euSAnEHb8TGUR2KiXN8jvSmKQJAMqqnJFs2TLPGpump/report · HTTP 200 · 08/12/2026 05:11 UTC
  - GoPlus: https://api.gopluslabs.io/api/v1/solana/token_security?contract_addresses=8euSAnEHb8TGUR2KiXN8jvSmKQJAMqqnJFs2TLPGpump · HTTP 200 · 08/12/2026 05:11 UTC
  - GeckoTerminal (velas 1 h): https://api.geckoterminal.com/api/v2/networks/solana/pools/NHPBcsPXtqVJ9bapm9U4meaKweX86uryxyaBM1qG3Yp/ohlcv/hour?limit=1000 · HTTP 200 · 08/12/2026 05:11 UTC
  - CoinGecko (ficha por contrato): https://api.coingecko.com/api/v3/coins/solana/contract/8euSAnEHb8TGUR2KiXN8jvSmKQJAMqqnJFs2TLPGpump · HTTP 404 · 08/12/2026 05:11 UTC
  - Binance (data-api): https://data-api.binance.vision/api/v3/exchangeInfo?symbol=FLOKIMASUSDT · HTTP 400 · 08/12/2026 05:11 UTC
  - Coinbase (API pública): https://api.exchange.coinbase.com/products/FLOKIMAS-USD · HTTP 404 · 08/12/2026 05:11 UTC
- **Consistencia entre fuentes** (diferencia relativa):
  - Liquidez DexScreener vs RugCheck: $49.292 vs $48.780 → 1,04%
  - Precio DexScreener vs último cierre 1 h de GeckoTerminal: $0,0005733 vs $0,0005725 → 0,14%
- **Auditar el score** (desde la raíz del repo; reloj fijado en el momento de la detección):

  ```bash
  python -c "import json,importlib.util as u;from unittest import mock;s=u.spec_from_file_location('s82','04_Config/scripts/script_82_final_detection.py');m=u.module_from_spec(s);s.loader.exec_module(m);d=json.load(open('02_Analisis/alerts/alert_8euSAnEHb8TGUR2KiXN8jvSmKQJAMqqnJFs2TLPGpump_2026-12-08_051131.json',encoding='utf-8'));d=d.get('8euSAnEHb8TGUR2KiXN8jvSmKQJAMqqnJFs2TLPGpump',d);p=mock.patch('time.time',return_value=1796706681);p.start();print(m.SCORING_VERSION,m.score_token(d['token'],d.get('dexscreener')))"
  ```

- **Regenerar este dossier:** `python 04_Config/scripts/script_113_dossier_builder.py --mint 8euSAnEHb8TGUR2KiXN8jvSmKQJAMqqnJFs2TLPGpump --chain solana --stdout`
- **Métrica dual de todas las alertas en sombra:** `python 04_Config/scripts/monitor_shadow.py`
- **Dossier:** versión 1.0 · armado 08/12/2026 05:11 UTC · modo live · huella de los datos de entrada (SHA-256 de `inputs` del .json): `43dea543345b5964…`
