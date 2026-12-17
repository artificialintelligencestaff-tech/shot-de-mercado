# Effective Optimism (E/OPT) — dossier

🎴 Memecoin en Solana (lanzada en pump.fun, migrada a pumpswap) · precio $0,0001489 · liquidez $27.600 · mcap $148.722 (al detectar)  
Detectado el 17/12/2026 23:45 UTC por: WS score alto, MCap > $100K, Volumen masivo (score 100, scorer 7.2.1)  
Cómo adquirirlo: Phantom → Jupiter · slippage 10%  
Ventana de la señal: hasta el 19/12/2026 23:45 UTC (< 48 h) · vigente: quedan 48,0 h  
Material educativo y documentación del método. No es asesoría financiera.  

---

## 🛒 1. Cómo adquirir E/OPT

Estudio de cómo se adquiere E/OPT, con los datos de su par.

**Ruta en Solana:** Phantom (https://phantom.app) o Solflare (https://solflare.com) → fondear con SOL o USDC → Jupiter (https://jup.ag) · alternativas: Raydium (https://raydium.io), Orca (https://www.orca.so)

La liquidez principal está en **pumpswap**; un agregador como Jupiter enruta la orden hacia ese pool.

Ruta por exchange centralizado: no cotiza en Binance ni en Coinbase (consulta 17/12/2026 23:46 UTC; CoinGecko sin ficha para este contrato).

### 1.1 Estudio de liquidez del par

| Momento | Pool principal | Liquidez (L) | Slippage sugerido | Impacto $100 | Impacto $1.000 | Impacto $10.000 | Orden con prima 1% | Orden con prima 3% |
|---|---|---|---|---|---|---|---|---|
| al detectar · 17/12/2026 23:45 UTC | pumpswap `DLyszv7…1dfV` | $27.600 | 10% | 0,725% | 7,246% | 72,463% | $138 | $414 |
| consulta 17/12/2026 23:46 UTC | pumpswap `DLyszv7…1dfV` | $27.789 | 10% | 0,720% | 7,197% | 71,972% | $139 | $417 |

Modelo: pool de producto constante sin comisiones, con la mitad de L del lado cotizado. La prima del precio promedio de ejecución sobre el spot es **2Δ/L**; el tamaño con prima x es **Δ = x·L/2**. Un agregador puede repartir la orden entre pools. Sin L conocida (bonding curve), el monto exacto lo muestra el DEX. Slippage por tramo de L [H, doc 24 §1.2].

### 1.2 Pasos

1. Instalar la wallet: Phantom (https://phantom.app) o Solflare (https://solflare.com)
2. Fondearla con SOL o USDC, comprados en Binance, Coinbase o Kraken y enviados a la dirección de la wallet. Dejar un resto de SOL para las comisiones de red
3. Conectar la wallet a Jupiter (https://jup.ag); la liquidez principal está en pumpswap
4. Pegar el mint y verificar que coincide carácter por carácter: `3pFhYK2maQYyVfuNJDs6FgutLPaMhfvR6PbZco5ppump`
5. Configurar el slippage: 10% (liquidez $27.789, consulta 17/12/2026 23:46 UTC)
6. Verificar el contrato en Solscan (https://solscan.io/token/3pFhYK2maQYyVfuNJDs6FgutLPaMhfvR6PbZco5ppump) y el par en DexScreener (https://dexscreener.com/solana/DLyszv7H3ocrVKWFq1sNCHW3RbP4zhU5yEHt145n1dfV); mint authority / freeze authority: revocada / revocada · holders 0 · top-10 n/d (consulta 17/12/2026 23:46 UTC)
7. Ejecutar el swap
8. Confirmar la transacción en Solscan. Si el token no aparece en la wallet, agregarlo pegando el mint

### 1.3 Verificación previa

- Contrato en Solscan: https://solscan.io/token/3pFhYK2maQYyVfuNJDs6FgutLPaMhfvR6PbZco5ppump
- Par en DexScreener: https://dexscreener.com/solana/DLyszv7H3ocrVKWFq1sNCHW3RbP4zhU5yEHt145n1dfV
- Página del lanzamiento (pump.fun): https://pump.fun/coin/3pFhYK2maQYyVfuNJDs6FgutLPaMhfvR6PbZco5ppump
- Datos para comparar: mint authority / freeze authority: revocada / revocada · holders 0 · top-10 n/d (consulta 17/12/2026 23:46 UTC)
- [P] enlaces de swap con el par precargado: pendientes de verificación manual de Dirección (doc 24 §1.5); hasta entonces, sitio oficial + mint para pegar

---

## 📊 2. Identificación del activo

| Campo | Valor | Fuente / momento |
|---|---|---|
| Nombre / symbol | Effective Optimism / E/OPT | registro de la detección (trending) |
| Mint / contrato | `3pFhYK2maQYyVfuNJDs6FgutLPaMhfvR6PbZco5ppump` | registro de la detección |
| Chain / DEX / par | Solana / pumpswap / `DLyszv7H3ocrVKWFq1sNCHW3RbP4zhU5yEHt145n1dfV` | DexScreener, al detectar (6 par(es) en la consulta 17/12/2026 23:46 UTC) |
| Deployer | n/d | n/d (fuente: RugCheck `creator`) |
| Par creado | 17/12/2026 22:35 UTC | DexScreener `pairCreatedAt` |
| Edad del par al detectar / al alertar / ahora | 70,5 min / 70,8 min / 71,1 min | cálculo con `pairCreatedAt` |
| Mint / freeze authority | revocada / revocada | RugCheck y GoPlus, consulta 17/12/2026 23:46 UTC |
| Holders / top-10 | 0 / n/d | RugCheck `totalHolders` y suma de `topHolders[:10].pct`, consulta 17/12/2026 23:46 UTC |
| Holders efectivos del top-10 | n/d | (Σp)² / Σp² sobre el top-10 de RugCheck: 10 = los diez con el mismo peso; 1 = uno concentra todo |
| Liquidez bloqueada | n/d | RugCheck `markets[].lp.lpLockedPct`, consulta 17/12/2026 23:46 UTC |
| Etiquetas de RugCheck | «Low Liquidity» | RugCheck `risks[].name` (texto de la fuente), consulta 17/12/2026 23:46 UTC |
| Links | DexScreener: https://dexscreener.com/solana/DLyszv7H3ocrVKWFq1sNCHW3RbP4zhU5yEHt145n1dfV · Solscan: https://solscan.io/token/3pFhYK2maQYyVfuNJDs6FgutLPaMhfvR6PbZco5ppump · pump.fun: https://pump.fun/coin/3pFhYK2maQYyVfuNJDs6FgutLPaMhfvR6PbZco5ppump · web / Telegram / X: no publicados en DexScreener | consulta 17/12/2026 23:46 UTC |

---

## 🧬 3. Naturaleza del activo

- **Tipo:** Memecoin (grupo a: memecoins micro-cap, doc 23) · origen: lanzada en pump.fun, migrada a pumpswap
- **Categoría / narrativa:** n/d (CoinGecko sin ficha para este contrato; sin narrativa en el registro curado)
- **Qué promete / qué representa:** sin descripción publicada (RugCheck `fileMeta.description` (metadata del token), consulta 17/12/2026 23:46 UTC)
- **Historia:**
  - Par creado el 17/12/2026 22:35 UTC (DexScreener `pairCreatedAt`).
  - Detectado el 17/12/2026 23:45 UTC, con el par a 70,5 min de creado: precio $0,0001489, mcap $148.722, liquidez $27.600.
  - Velas de 1 h de GeckoTerminal (2, desde 17/12/2026 22:00 UTC): apertura $0,00002359 · máximo $0,0002786 (17/12/2026 23:00 UTC) · mínimo $0,00001689 (17/12/2026 22:00 UTC) · último cierre $0,0001631.
  - En la consulta 17/12/2026 23:46 UTC: precio $0,0001507, liquidez $27.789, FDV $150.540.

---

## 🔬 4. Método científico aplicado

**Score:** suma de componentes de `script_82.score_token`, recortada a 0–100. Registrado con el scorer **7.2.1**; vigente: **7.2.1**. Tabla de componentes: Anexo C del doc 24.

**Datos de entrada** (DexScreener vía script_82, al detectar: 17/12/2026 23:45 UTC):

| Dato | Valor |
|---|---|
| Precio | $0,0001489 |
| Liquidez | $27.600 |
| MCap | $148.722 |
| Volumen 24 h | $1.942.161 |
| Cambio 24 h | +527% |
| Cambio m5 / h1 | +9,1% / +99,6% |
| Volumen m5 / h1 | $198.150 / $1.623.410 |
| Trades m5 (compras / ventas) | 1.539 / 1.436 |
| Edad del par | 70,5 min |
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

Desglose reconstruido desde los motivos registrados; suma 100 = score registrado 100 [V].

| Componente | Condición | Valor observado | Puntos |
|---|---|---|---|
| Score del feed | score WS × 0,3 | WS 80 × 0,3 | +24,0 |
| MCap | ≥ $100K | $148.722 | +15 |
| Volumen 24 h | ≥ $1M | $1.942.161 | +20 |
| Momentum | m5 > 0 y h1 > 0 (par maduro) | m5 +9,1% · h1 +99,6% | +20 |
| Edge temprano | edad < 4 h (par maduro) | edad 70,5 min | +8 |
| Volumen m5 | > $1K (par maduro) | $198.150 | +10 |
| Liquidez | ≥ $20K | $27.600 | +5 |
| Cambio 24 h | ≥ +50% | +527% | +10 |
| Sobrecompra | cambio 24 h > 500% con liq/mcap ≥ 3% | +527% · liq/mcap 18,6% | +0 |
| **Total** | recortado a 0–100 |  | **100** |

**Recalculado con el scorer vigente 7.2.1** sobre los mismos datos (reloj fijado en 2026-12-17T23:45:36+00:00, sin estado previo): **100** · motivos: WS score alto, MCap > $100K, Volumen masivo, Momentum corto+medio positivo, Edge temprano (<4h), Volumen activo m5 (>$1K), Liquidez mínima, Pump 24h, SOBRECOMPRA MEDIA (>500%) + liq/mcap=18.6% >=3% (sin penalización).

**Población** (scorer 7.2.1, 02_Analisis/shadow_v4/_accumulated.json): 131 de 48.325 tokens analizados (0,27%) quedan ≥ 56. Con score 100, este activo queda en el percentil 99,9 de esa población.
**Baseline de la primaria:** 10,5% (tasa de la población sin filtro, doc 22 §1.1).

---

## ⏱️ 6. Vigencia estimada

- **Ventana operativa:** < 48 h desde 17/12/2026 23:45 UTC, hasta 19/12/2026 23:45 UTC · vigente: quedan 48,0 h.
- **Aceleración al detectar:** cambio m5 +9,1% · h1 +99,6% · h24 +527% · volumen m5/h1 0,12 · edad del par 70,5 min.
- **Precio de entrada** (alerta): $0,0001489.
- **Consulta 17/12/2026 23:46 UTC:** $0,0001507 (+1,2% vs la entrada).
- **Métrica dual de este activo:** n/d (sin consulta de velas).
- **Duración histórica de eventos similares** (aciertos primarios del legado v7.1, n = 38 de 75 con velas, medianas): máximo +113% · mínimo posterior -99,6% · último precio a 48 h -99,5%.

---

## 📚 7. Fuentes verificables

- **Registro de la detección:** `02_Analisis/alerts/alert_3pFhYK2maQYyVfuNJDs6FgutLPaMhfvR6PbZco5ppump_2026-12-17_234550.json` · blob `360c374d7bb11f2ab6ec82bc261f30fd8dca748a` · commit pendiente (archivo sin commitear)
- **Archivo de la corrida:** `01_Datos_Crudos/final_detection/detection_2026-12-17_234030.json` · blob `66411b06b8fd3e4135441126543e47aa524b3132` · commit pendiente (archivo sin commitear)
- **Alerta:** `02_Analisis/alerts/_all_alerts.json`, timestamp `2026-12-17_234550`, status `active_tracking`.
- **Consultas:**
  - DexScreener (vía script_82): https://api.dexscreener.com/latest/dex/tokens/3pFhYK2maQYyVfuNJDs6FgutLPaMhfvR6PbZco5ppump · registro · 17/12/2026 23:45 UTC
  - DexScreener: https://api.dexscreener.com/latest/dex/tokens/3pFhYK2maQYyVfuNJDs6FgutLPaMhfvR6PbZco5ppump · HTTP 200 · 17/12/2026 23:46 UTC
  - RugCheck: https://api.rugcheck.xyz/v1/tokens/3pFhYK2maQYyVfuNJDs6FgutLPaMhfvR6PbZco5ppump/report · HTTP 200 · 17/12/2026 23:46 UTC
  - GoPlus: https://api.gopluslabs.io/api/v1/solana/token_security?contract_addresses=3pFhYK2maQYyVfuNJDs6FgutLPaMhfvR6PbZco5ppump · HTTP 200 · 17/12/2026 23:46 UTC
  - GeckoTerminal (velas 1 h): https://api.geckoterminal.com/api/v2/networks/solana/pools/DLyszv7H3ocrVKWFq1sNCHW3RbP4zhU5yEHt145n1dfV/ohlcv/hour?limit=1000 · HTTP 200 · 17/12/2026 23:46 UTC
  - CoinGecko (ficha por contrato): https://api.coingecko.com/api/v3/coins/solana/contract/3pFhYK2maQYyVfuNJDs6FgutLPaMhfvR6PbZco5ppump · HTTP 404 · 17/12/2026 23:46 UTC
- **Consistencia entre fuentes** (diferencia relativa):
  - Precio DexScreener vs último cierre 1 h de GeckoTerminal: $0,0001507 vs $0,0001631 → 7,60%
- **Auditar el score** (desde la raíz del repo; reloj fijado en el momento de la detección):

  ```bash
  python -c "import json,importlib.util as u;from unittest import mock;s=u.spec_from_file_location('s82','04_Config/scripts/script_82_final_detection.py');m=u.module_from_spec(s);s.loader.exec_module(m);d=json.load(open('02_Analisis/alerts/alert_3pFhYK2maQYyVfuNJDs6FgutLPaMhfvR6PbZco5ppump_2026-12-17_234550.json',encoding='utf-8'));d=d.get('3pFhYK2maQYyVfuNJDs6FgutLPaMhfvR6PbZco5ppump',d);p=mock.patch('time.time',return_value=1797551136);p.start();print(m.SCORING_VERSION,m.score_token(d['token'],d.get('dexscreener')))"
  ```

- **Regenerar este dossier:** `python 04_Config/scripts/script_113_dossier_builder.py --mint 3pFhYK2maQYyVfuNJDs6FgutLPaMhfvR6PbZco5ppump --chain solana --stdout`
- **Métrica dual de todas las alertas en sombra:** `python 04_Config/scripts/monitor_shadow.py`
- **Dossier:** versión 1.0 · armado 17/12/2026 23:46 UTC · modo live · huella de los datos de entrada (SHA-256 de `inputs` del .json): `50a7f2a4ef385810…`
