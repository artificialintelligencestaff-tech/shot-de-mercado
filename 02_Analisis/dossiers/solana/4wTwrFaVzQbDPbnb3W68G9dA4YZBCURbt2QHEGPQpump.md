# P=U55Y (P=U55Y) — dossier

🎴 Memecoin en Solana (lanzada en pump.fun, migrada a pumpswap) · precio $0,0004092 · liquidez $40.310 · mcap $409.236 (al detectar)  
Detectado el 05/12/2026 19:08 UTC por: WS score muy alto, MCap > $100K, Volumen alto (score 100, scorer 7.2.1+early-0.2)  
Cómo adquirirlo: Phantom → Jupiter · slippage 10%  
Ventana de la señal: hasta el 07/12/2026 19:08 UTC (< 48 h) · vigente: quedan 42,1 h  
Material educativo y documentación del método. No es asesoría financiera.  

---

## 🛒 1. Cómo adquirir P=U55Y

Estudio de cómo se adquiere P=U55Y, con los datos de su par.

**Ruta en Solana:** Phantom (https://phantom.app) o Solflare (https://solflare.com) → fondear con SOL o USDC → Jupiter (https://jup.ag) · alternativas: Raydium (https://raydium.io), Orca (https://www.orca.so)

La liquidez principal está en **pumpswap**; un agregador como Jupiter enruta la orden hacia ese pool.

Ruta por exchange centralizado: no cotiza en Binance ni en Coinbase (consulta 06/12/2026 01:04 UTC; CoinGecko sin ficha para este contrato).

### 1.1 Estudio de liquidez del par

| Momento | Pool principal | Liquidez (L) | Slippage sugerido | Impacto $100 | Impacto $1.000 | Impacto $10.000 | Orden con prima 1% | Orden con prima 3% |
|---|---|---|---|---|---|---|---|---|
| al detectar · 05/12/2026 19:08 UTC | pumpswap `2hEL6YS…eYGt` | $40.310 | 10% | 0,496% | 4,962% | 49,616% | $202 | $605 |
| consulta 06/12/2026 01:04 UTC | pumpswap `2hEL6YS…eYGt` | $1.220 | 10% | 16,392% | 163,922% | 1.639,223% | $6 | $18 |

Modelo: pool de producto constante sin comisiones, con la mitad de L del lado cotizado. La prima del precio promedio de ejecución sobre el spot es **2Δ/L**; el tamaño con prima x es **Δ = x·L/2**. Un agregador puede repartir la orden entre pools. Sin L conocida (bonding curve), el monto exacto lo muestra el DEX. Slippage por tramo de L [H, doc 24 §1.2].

### 1.2 Pasos

1. Instalar la wallet: Phantom (https://phantom.app) o Solflare (https://solflare.com)
2. Fondearla con SOL o USDC, comprados en Binance, Coinbase o Kraken y enviados a la dirección de la wallet. Dejar un resto de SOL para las comisiones de red
3. Conectar la wallet a Jupiter (https://jup.ag); la liquidez principal está en pumpswap
4. Pegar el mint y verificar que coincide carácter por carácter: `4wTwrFaVzQbDPbnb3W68G9dA4YZBCURbt2QHEGPQpump`
5. Configurar el slippage: 10% (liquidez $1.220, consulta 06/12/2026 01:04 UTC)
6. Verificar el contrato en Solscan (https://solscan.io/token/4wTwrFaVzQbDPbnb3W68G9dA4YZBCURbt2QHEGPQpump) y el par en DexScreener (https://dexscreener.com/solana/2hEL6YSTCoL8HCa8uSMY6TKPjAN5GQZY9UqSFGPZeYGt); mint authority / freeze authority: revocada / revocada · holders 250 · top-10 99,82% (consulta 06/12/2026 01:04 UTC)
7. Ejecutar el swap
8. Confirmar la transacción en Solscan. Si el token no aparece en la wallet, agregarlo pegando el mint

### 1.3 Verificación previa

- Contrato en Solscan: https://solscan.io/token/4wTwrFaVzQbDPbnb3W68G9dA4YZBCURbt2QHEGPQpump
- Par en DexScreener: https://dexscreener.com/solana/2hEL6YSTCoL8HCa8uSMY6TKPjAN5GQZY9UqSFGPZeYGt
- Página del lanzamiento (pump.fun): https://pump.fun/coin/4wTwrFaVzQbDPbnb3W68G9dA4YZBCURbt2QHEGPQpump
- Datos para comparar: mint authority / freeze authority: revocada / revocada · holders 250 · top-10 99,82% (consulta 06/12/2026 01:04 UTC)
- [P] enlaces de swap con el par precargado: pendientes de verificación manual de Dirección (doc 24 §1.5); hasta entonces, sitio oficial + mint para pegar

---

## 📊 2. Identificación del activo

| Campo | Valor | Fuente / momento |
|---|---|---|
| Nombre / symbol | P=U55Y / P=U55Y | registro de la detección (trending) |
| Mint / contrato | `4wTwrFaVzQbDPbnb3W68G9dA4YZBCURbt2QHEGPQpump` | registro de la detección |
| Chain / DEX / par | Solana / pumpswap / `2hEL6YSTCoL8HCa8uSMY6TKPjAN5GQZY9UqSFGPZeYGt` | DexScreener, al detectar (2 par(es) en la consulta 06/12/2026 01:04 UTC) |
| Deployer | `DMPt65XQXFGHttN1KHgFwAMSBh1Tp7V1DbNKvt2RW6fe` | RugCheck `creator` |
| Par creado | 05/12/2026 16:25 UTC | DexScreener `pairCreatedAt` |
| Edad del par al detectar / al alertar / ahora | 2,7 h / 2,7 h / 8,7 h | cálculo con `pairCreatedAt` |
| Mint / freeze authority | revocada / revocada | RugCheck y GoPlus, consulta 06/12/2026 01:04 UTC |
| Holders / top-10 | 250 / 99,82% | RugCheck `totalHolders` y suma de `topHolders[:10].pct`, consulta 06/12/2026 01:04 UTC |
| Holders efectivos del top-10 | 1,0 | (Σp)² / Σp² sobre el top-10 de RugCheck: 10 = los diez con el mismo peso; 1 = uno concentra todo |
| Liquidez bloqueada | pump_fun_amm 100% | RugCheck `markets[].lp.lpLockedPct`, consulta 06/12/2026 01:04 UTC |
| Etiquetas de RugCheck | «Low Liquidity» | RugCheck `risks[].name` (texto de la fuente), consulta 06/12/2026 01:04 UTC |
| Links | DexScreener: https://dexscreener.com/solana/2hEL6YSTCoL8HCa8uSMY6TKPjAN5GQZY9UqSFGPZeYGt · Solscan: https://solscan.io/token/4wTwrFaVzQbDPbnb3W68G9dA4YZBCURbt2QHEGPQpump · pump.fun: https://pump.fun/coin/4wTwrFaVzQbDPbnb3W68G9dA4YZBCURbt2QHEGPQpump · web: https://www.pu55ysol.lol/ · twitter: https://x.com/PU55Y_sol | consulta 06/12/2026 01:04 UTC |

---

## 🧬 3. Naturaleza del activo

- **Tipo:** Memecoin (grupo a: memecoins micro-cap, doc 23) · origen: lanzada en pump.fun, migrada a pumpswap
- **Categoría / narrativa:** n/d (CoinGecko sin ficha para este contrato; sin narrativa en el registro curado)
- **Qué promete / qué representa:** sin descripción publicada (RugCheck `fileMeta.description` (metadata del token), consulta 06/12/2026 01:04 UTC)
- **Historia:**
  - Par creado el 05/12/2026 16:25 UTC (DexScreener `pairCreatedAt`).
  - Detectado el 05/12/2026 19:08 UTC, con el par a 2,7 h de creado: precio $0,0004092, mcap $409.236, liquidez $40.310.
  - Velas de 1 h de GeckoTerminal (9, desde 05/12/2026 16:00 UTC): apertura $0,00004788 · máximo $0,0005596 (05/12/2026 22:00 UTC) · mínimo $0,000001122 (05/12/2026 23:00 UTC) · último cierre $0,000001131.
  - En la consulta 06/12/2026 01:04 UTC: precio $0,000001126, liquidez $1.220, FDV $1.126.

---

## 🔬 4. Método científico aplicado

**Score:** suma de componentes de `script_82.score_token`, recortada a 0–100. Registrado con el scorer **7.2.1+early-0.2**; vigente: **7.2.1**. Tabla de componentes: Anexo C del doc 24.

**Datos de entrada** (DexScreener vía script_82, al detectar: 05/12/2026 19:08 UTC):

| Dato | Valor |
|---|---|
| Precio | $0,0004092 |
| Liquidez | $40.310 |
| MCap | $409.236 |
| Volumen 24 h | $375.978 |
| Cambio 24 h | +753% |
| Cambio m5 / h1 | -4,8% / -0,1% |
| Volumen m5 / h1 | $3.900 / $60.400 |
| Trades m5 (compras / ventas) | 172 / 41 |
| Edad del par | 2,7 h |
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
| Score del feed | score WS × 0,3 | WS 82 × 0,3 | +24,6 |
| MCap | ≥ $100K | $409.236 | +15 |
| Volumen 24 h | ≥ $100K | $375.978 | +15 |
| Buy pressure m5 | > 60% (par maduro) | 81% | +25 |
| Edge temprano | edad < 4 h (par maduro) | edad 2,7 h | +8 |
| Volumen m5 | > $1K (par maduro) | $3.900 | +10 |
| Liquidez | ≥ $20K | $40.310 | +5 |
| Cambio 24 h | ≥ +50% | +753% | +10 |
| Sobrecompra | cambio 24 h > 500% con liq/mcap ≥ 3% | +753% · liq/mcap 9,8% | +0 |
| **Total** | recortado a 0–100 |  | **100** |

**Recalculado con el scorer vigente 7.2.1** sobre los mismos datos (reloj fijado en 2026-12-05T19:08:13+00:00, sin estado previo): **100** · motivos: WS score muy alto, MCap > $100K, Volumen alto, Buy pressure >60%, Edge temprano (<4h), Volumen activo m5 (>$1K), Liquidez mínima, Pump 24h, SOBRECOMPRA MEDIA (>500%) + liq/mcap=9.8% >=3% (sin penalización).

**Población** (scorer 7.2.1, 02_Analisis/shadow_v4/_accumulated.json): 116 de 47.990 tokens analizados (0,24%) quedan ≥ 56. Con score 100, este activo queda en el percentil 99,9 de esa población.
**Baseline de la primaria:** 10,5% (tasa de la población sin filtro, doc 22 §1.1).

---

## ⏱️ 6. Vigencia estimada

- **Ventana operativa:** < 48 h desde 05/12/2026 19:08 UTC, hasta 07/12/2026 19:08 UTC · vigente: quedan 42,1 h.
- **Aceleración al detectar:** cambio m5 -4,8% · h1 -0,1% · h24 +753% · volumen m5/h1 0,06 · edad del par 2,7 h.
- **Precio de entrada** (alerta): $0,0004092.
- **Consulta 06/12/2026 01:04 UTC:** $0,000001126 (-99,7% vs la entrada).
- **Métrica dual de este activo:** n/d (sin consulta de velas).
- **Duración histórica de eventos similares** (aciertos primarios del legado v7.1, n = 38 de 75 con velas, medianas): máximo +113% · mínimo posterior -99,6% · último precio a 48 h -99,5%.

---

## 📚 7. Fuentes verificables

- **Registro de la detección:** `02_Analisis/alerts/alert_4wTwrFaVzQbDPbnb3W68G9dA4YZBCURbt2QHEGPQpump_2026-12-05_190813.json` · blob `5a68b8d4920520c4efcc7c408db8dac2f8a88060` · commit `16a1d5b` (2026-12-06T00:39:45Z)
- **Archivo de la corrida:** `01_Datos_Crudos/final_detection/detection_2026-12-05_190223.json` · blob `71cfacb14b9596bdb9b331f1fba30ab1fb6ea690` · commit `16a1d5b` (2026-12-06T00:39:45Z)
- **Alerta:** `02_Analisis/alerts/_all_alerts.json`, timestamp `2026-12-05_190813`, status `active_tracking`.
- **Consultas:**
  - DexScreener (vía script_82): https://api.dexscreener.com/latest/dex/tokens/4wTwrFaVzQbDPbnb3W68G9dA4YZBCURbt2QHEGPQpump · registro · 05/12/2026 19:08 UTC
  - DexScreener: https://api.dexscreener.com/latest/dex/tokens/4wTwrFaVzQbDPbnb3W68G9dA4YZBCURbt2QHEGPQpump · HTTP 200 · 06/12/2026 01:04 UTC
  - RugCheck: https://api.rugcheck.xyz/v1/tokens/4wTwrFaVzQbDPbnb3W68G9dA4YZBCURbt2QHEGPQpump/report · HTTP 200 · 06/12/2026 01:05 UTC
  - GoPlus: https://api.gopluslabs.io/api/v1/solana/token_security?contract_addresses=4wTwrFaVzQbDPbnb3W68G9dA4YZBCURbt2QHEGPQpump · HTTP 200 · 06/12/2026 01:05 UTC
  - GeckoTerminal (velas 1 h): https://api.geckoterminal.com/api/v2/networks/solana/pools/2hEL6YSTCoL8HCa8uSMY6TKPjAN5GQZY9UqSFGPZeYGt/ohlcv/hour?limit=1000 · HTTP 200 · 06/12/2026 01:05 UTC
  - CoinGecko (ficha por contrato): https://api.coingecko.com/api/v3/coins/solana/contract/4wTwrFaVzQbDPbnb3W68G9dA4YZBCURbt2QHEGPQpump · HTTP 404 · 06/12/2026 01:05 UTC
- **Consistencia entre fuentes** (diferencia relativa):
  - Liquidez DexScreener vs RugCheck: $1.220 vs $1.228 → 0,62%
  - Precio DexScreener vs último cierre 1 h de GeckoTerminal: $0,000001126 vs $0,000001131 → 0,46%
- **Auditar el score** (desde la raíz del repo; reloj fijado en el momento de la detección):

  ```bash
  python -c "import json,importlib.util as u;from unittest import mock;s=u.spec_from_file_location('s82','04_Config/scripts/script_82_final_detection.py');m=u.module_from_spec(s);s.loader.exec_module(m);d=json.load(open('02_Analisis/alerts/alert_4wTwrFaVzQbDPbnb3W68G9dA4YZBCURbt2QHEGPQpump_2026-12-05_190813.json',encoding='utf-8'));d=d.get('4wTwrFaVzQbDPbnb3W68G9dA4YZBCURbt2QHEGPQpump',d);p=mock.patch('time.time',return_value=1796497693);p.start();print(m.SCORING_VERSION,m.score_token(d['token'],d.get('dexscreener')))"
  ```

- **Regenerar este dossier:** `python 04_Config/scripts/script_113_dossier_builder.py --mint 4wTwrFaVzQbDPbnb3W68G9dA4YZBCURbt2QHEGPQpump --chain solana --stdout`
- **Métrica dual de todas las alertas en sombra:** `python 04_Config/scripts/monitor_shadow.py`
- **Dossier:** versión 1.0 · armado 06/12/2026 01:05 UTC · modo live · huella de los datos de entrada (SHA-256 de `inputs` del .json): `0f09cd04a37ebae5…`
