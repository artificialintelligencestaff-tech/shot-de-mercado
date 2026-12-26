# Help Somebody (wobbles) — dossier

🎴 Memecoin en Solana (lanzada en pump.fun, migrada a pumpswap) · precio $0,0003594 · liquidez $40.372 · mcap $359.455 (al detectar)  
Detectado el 25/12/2026 21:12 UTC por: WS score muy alto, MCap > $100K, Volumen alto (score 100, scorer 7.2.1+early-0.2)  
Cómo adquirirlo: Phantom → Jupiter · slippage 10%  
Ventana de la señal: hasta el 27/12/2026 21:12 UTC (< 48 h) · vigente: quedan 43,8 h  
Material educativo y documentación del método. No es asesoría financiera.  

---

## 🛒 1. Cómo adquirir wobbles

Estudio de cómo se adquiere wobbles, con los datos de su par.

**Ruta en Solana:** Phantom (https://phantom.app) o Solflare (https://solflare.com) → fondear con SOL o USDC → Jupiter (https://jup.ag) · alternativas: Raydium (https://raydium.io), Orca (https://www.orca.so)

La liquidez principal está en **pumpswap**; un agregador como Jupiter enruta la orden hacia ese pool.

Ruta por exchange centralizado: no cotiza en Binance ni en Coinbase (consulta 26/12/2026 01:23 UTC; CoinGecko sin ficha para este contrato).

### 1.1 Estudio de liquidez del par

| Momento | Pool principal | Liquidez (L) | Slippage sugerido | Impacto $100 | Impacto $1.000 | Impacto $10.000 | Orden con prima 1% | Orden con prima 3% |
|---|---|---|---|---|---|---|---|---|
| al detectar · 25/12/2026 21:12 UTC | pumpswap `8AQGNc6…ZuyR` | $40.372 | 10% | 0,495% | 4,954% | 49,539% | $202 | $606 |
| consulta 26/12/2026 01:23 UTC | pumpswap `8AQGNc6…ZuyR` | $16.154 | 10% | 1,238% | 12,381% | 123,806% | $81 | $242 |

Modelo: pool de producto constante sin comisiones, con la mitad de L del lado cotizado. La prima del precio promedio de ejecución sobre el spot es **2Δ/L**; el tamaño con prima x es **Δ = x·L/2**. Un agregador puede repartir la orden entre pools. Sin L conocida (bonding curve), el monto exacto lo muestra el DEX. Slippage por tramo de L [H, doc 24 §1.2].

### 1.2 Pasos

1. Instalar la wallet: Phantom (https://phantom.app) o Solflare (https://solflare.com)
2. Fondearla con SOL o USDC, comprados en Binance, Coinbase o Kraken y enviados a la dirección de la wallet. Dejar un resto de SOL para las comisiones de red
3. Conectar la wallet a Jupiter (https://jup.ag); la liquidez principal está en pumpswap
4. Pegar el mint y verificar que coincide carácter por carácter: `49wR7hXJhdJQ5Ji6S6gvQFBkNE7wS6EZL87pz2YSpump`
5. Configurar el slippage: 10% (liquidez $16.154, consulta 26/12/2026 01:23 UTC)
6. Verificar el contrato en Solscan (https://solscan.io/token/49wR7hXJhdJQ5Ji6S6gvQFBkNE7wS6EZL87pz2YSpump) y el par en DexScreener (https://dexscreener.com/solana/8AQGNc6kWFnBGTG4FSgrrwL5UitKeBoc4AHKBVvyZuyR); mint authority / freeze authority: revocada / revocada · holders 10.107 · top-10 22,15% (consulta 26/12/2026 01:23 UTC)
7. Ejecutar el swap
8. Confirmar la transacción en Solscan. Si el token no aparece en la wallet, agregarlo pegando el mint

### 1.3 Verificación previa

- Contrato en Solscan: https://solscan.io/token/49wR7hXJhdJQ5Ji6S6gvQFBkNE7wS6EZL87pz2YSpump
- Par en DexScreener: https://dexscreener.com/solana/8AQGNc6kWFnBGTG4FSgrrwL5UitKeBoc4AHKBVvyZuyR
- Página del lanzamiento (pump.fun): https://pump.fun/coin/49wR7hXJhdJQ5Ji6S6gvQFBkNE7wS6EZL87pz2YSpump
- Datos para comparar: mint authority / freeze authority: revocada / revocada · holders 10.107 · top-10 22,15% (consulta 26/12/2026 01:23 UTC)
- [P] enlaces de swap con el par precargado: pendientes de verificación manual de Dirección (doc 24 §1.5); hasta entonces, sitio oficial + mint para pegar

---

## 📊 2. Identificación del activo

| Campo | Valor | Fuente / momento |
|---|---|---|
| Nombre / symbol | Help Somebody / wobbles | registro de la detección (trending) |
| Mint / contrato | `49wR7hXJhdJQ5Ji6S6gvQFBkNE7wS6EZL87pz2YSpump` | registro de la detección |
| Chain / DEX / par | Solana / pumpswap / `8AQGNc6kWFnBGTG4FSgrrwL5UitKeBoc4AHKBVvyZuyR` | DexScreener, al detectar (4 par(es) en la consulta 26/12/2026 01:23 UTC) |
| Deployer | `CznPgJz4AzXm64D3seXvHUHymkFZzK4HkDhNivfbUMRV` | RugCheck `creator` |
| Par creado | 25/12/2026 18:10 UTC | DexScreener `pairCreatedAt` |
| Edad del par al detectar / al alertar / ahora | 3,0 h / 3,0 h / 7,2 h | cálculo con `pairCreatedAt` |
| Mint / freeze authority | revocada / revocada | RugCheck y GoPlus, consulta 26/12/2026 01:23 UTC |
| Holders / top-10 | 10.107 / 22,15% | RugCheck `totalHolders` y suma de `topHolders[:10].pct`, consulta 26/12/2026 01:23 UTC |
| Holders efectivos del top-10 | 2,2 | (Σp)² / Σp² sobre el top-10 de RugCheck: 10 = los diez con el mismo peso; 1 = uno concentra todo |
| Liquidez bloqueada | pump_fun_amm 100% | RugCheck `markets[].lp.lpLockedPct`, consulta 26/12/2026 01:23 UTC |
| Etiquetas de RugCheck | ninguna | RugCheck `risks[].name` (texto de la fuente), consulta 26/12/2026 01:23 UTC |
| Links | DexScreener: https://dexscreener.com/solana/8AQGNc6kWFnBGTG4FSgrrwL5UitKeBoc4AHKBVvyZuyR · Solscan: https://solscan.io/token/49wR7hXJhdJQ5Ji6S6gvQFBkNE7wS6EZL87pz2YSpump · pump.fun: https://pump.fun/coin/49wR7hXJhdJQ5Ji6S6gvQFBkNE7wS6EZL87pz2YSpump · web: https://www.wobblescoin.lol/ · twitter: https://x.com/TheWobbleCoin | consulta 26/12/2026 01:23 UTC |

---

## 🧬 3. Naturaleza del activo

- **Tipo:** Memecoin (grupo a: memecoins micro-cap, doc 23) · origen: lanzada en pump.fun, migrada a pumpswap
- **Categoría / narrativa:** n/d (CoinGecko sin ficha para este contrato; sin narrativa en el registro curado)
- **Qué promete / qué representa:** sin descripción publicada (RugCheck `fileMeta.description` (metadata del token), consulta 26/12/2026 01:23 UTC)
- **Historia:**
  - Par creado el 25/12/2026 18:10 UTC (DexScreener `pairCreatedAt`).
  - Detectado el 25/12/2026 21:12 UTC, con el par a 3,0 h de creado: precio $0,0003594, mcap $359.455, liquidez $40.372.
  - Velas de 1 h de GeckoTerminal (8, desde 25/12/2026 18:00 UTC): apertura $0,00006912 · máximo $0,0005975 (25/12/2026 20:00 UTC) · mínimo $0,00002586 (25/12/2026 22:00 UTC) · último cierre $0,00005844.
  - En la consulta 26/12/2026 01:23 UTC: precio $0,00005921, liquidez $16.154, FDV $59.215.

---

## 🔬 4. Método científico aplicado

**Score:** suma de componentes de `script_82.score_token`, recortada a 0–100. Registrado con el scorer **7.2.1+early-0.2**; vigente: **7.2.1**. Tabla de componentes: Anexo C del doc 24.

**Datos de entrada** (DexScreener vía script_82, al detectar: 25/12/2026 21:12 UTC):

| Dato | Valor |
|---|---|
| Precio | $0,0003594 |
| Liquidez | $40.372 |
| MCap | $359.455 |
| Volumen 24 h | $882.557 |
| Cambio 24 h | +417% |
| Cambio m5 / h1 | +7,9% / +72,9% |
| Volumen m5 / h1 | $4.758 / $247.917 |
| Trades m5 (compras / ventas) | 1.082 / 436 |
| Edad del par | 3,0 h |
| Score del feed (WS) | 83 |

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
| Score del feed | score WS × 0,3 | WS 83 × 0,3 | +24,9 |
| MCap | ≥ $100K | $359.455 | +15 |
| Volumen 24 h | ≥ $100K | $882.557 | +15 |
| Buy pressure m5 | > 60% (par maduro) | 71% | +25 |
| Momentum | m5 > 0 y h1 > 0 (par maduro) | m5 +7,9% · h1 +72,9% | +20 |
| Edge temprano | edad < 4 h (par maduro) | edad 3,0 h | +8 |
| Volumen m5 | > $1K (par maduro) | $4.758 | +10 |
| Liquidez | ≥ $20K | $40.372 | +5 |
| Cambio 24 h | ≥ +50% | +417% | +10 |
| **Total** | recortado a 0–100 |  | **100** |

**Recalculado con el scorer vigente 7.2.1** sobre los mismos datos (reloj fijado en 2026-12-25T21:12:28+00:00, sin estado previo): **100** · motivos: WS score muy alto, MCap > $100K, Volumen alto, Buy pressure >60%, Momentum corto+medio positivo, Edge temprano (<4h), Volumen activo m5 (>$1K), Liquidez mínima, Pump 24h.

**Población** (scorer 7.2.1, 02_Analisis/shadow_v4/_accumulated.json): 144 de 49.032 tokens analizados (0,29%) quedan ≥ 56. Con score 100, este activo queda en el percentil 99,9 de esa población.
**Baseline de la primaria:** 10,5% (tasa de la población sin filtro, doc 22 §1.1).

---

## ⏱️ 6. Vigencia estimada

- **Ventana operativa:** < 48 h desde 25/12/2026 21:12 UTC, hasta 27/12/2026 21:12 UTC · vigente: quedan 43,8 h.
- **Aceleración al detectar:** cambio m5 +7,9% · h1 +72,9% · h24 +417% · volumen m5/h1 0,02 · edad del par 3,0 h.
- **Precio de entrada** (alerta): $0,0003594.
- **Consulta 26/12/2026 01:23 UTC:** $0,00005921 (-83,5% vs la entrada).
- **Métrica dual de este activo:** n/d (sin consulta de velas).
- **Duración histórica de eventos similares** (aciertos primarios del legado v7.1, n = 38 de 75 con velas, medianas): máximo +113% · mínimo posterior -99,6% · último precio a 48 h -99,5%.

---

## 📚 7. Fuentes verificables

- **Registro de la detección:** `02_Analisis/alerts/alert_49wR7hXJhdJQ5Ji6S6gvQFBkNE7wS6EZL87pz2YSpump_2026-12-25_211228.json` · blob `e87588afd9aba214f3bb120751264ce6b73e3e82` · commit `394c8d6` (2026-12-26T00:42:00Z)
- **Archivo de la corrida:** `01_Datos_Crudos/final_detection/detection_2026-12-25_210627.json` · blob `37dbe8b38a57dbe6b699e78d74dfbe8db6fe3fd9` · commit `394c8d6` (2026-12-26T00:42:00Z)
- **Alerta:** `02_Analisis/alerts/_all_alerts.json`, timestamp `2026-12-25_211228`, status `active_tracking`.
- **Consultas:**
  - DexScreener (vía script_82): https://api.dexscreener.com/latest/dex/tokens/49wR7hXJhdJQ5Ji6S6gvQFBkNE7wS6EZL87pz2YSpump · registro · 25/12/2026 21:12 UTC
  - DexScreener: https://api.dexscreener.com/latest/dex/tokens/49wR7hXJhdJQ5Ji6S6gvQFBkNE7wS6EZL87pz2YSpump · HTTP 200 · 26/12/2026 01:23 UTC
  - RugCheck: https://api.rugcheck.xyz/v1/tokens/49wR7hXJhdJQ5Ji6S6gvQFBkNE7wS6EZL87pz2YSpump/report · HTTP 200 · 26/12/2026 01:23 UTC
  - GoPlus: https://api.gopluslabs.io/api/v1/solana/token_security?contract_addresses=49wR7hXJhdJQ5Ji6S6gvQFBkNE7wS6EZL87pz2YSpump · HTTP 200 · 26/12/2026 01:23 UTC
  - GeckoTerminal (velas 1 h): https://api.geckoterminal.com/api/v2/networks/solana/pools/8AQGNc6kWFnBGTG4FSgrrwL5UitKeBoc4AHKBVvyZuyR/ohlcv/hour?limit=1000 · HTTP 200 · 26/12/2026 01:23 UTC
  - CoinGecko (ficha por contrato): https://api.coingecko.com/api/v3/coins/solana/contract/49wR7hXJhdJQ5Ji6S6gvQFBkNE7wS6EZL87pz2YSpump · HTTP 404 · 26/12/2026 01:23 UTC
  - Binance (data-api): https://data-api.binance.vision/api/v3/exchangeInfo?symbol=WOBBLESUSDT · HTTP 400 · 26/12/2026 01:23 UTC
  - Coinbase (API pública): https://api.exchange.coinbase.com/products/WOBBLES-USD · HTTP 404 · 26/12/2026 01:23 UTC
- **Consistencia entre fuentes** (diferencia relativa):
  - Liquidez DexScreener vs RugCheck: $16.154 vs $16.160 → 0,03%
  - Precio DexScreener vs último cierre 1 h de GeckoTerminal: $0,00005921 vs $0,00005844 → 1,30%
- **Auditar el score** (desde la raíz del repo; reloj fijado en el momento de la detección):

  ```bash
  python -c "import json,importlib.util as u;from unittest import mock;s=u.spec_from_file_location('s82','04_Config/scripts/script_82_final_detection.py');m=u.module_from_spec(s);s.loader.exec_module(m);d=json.load(open('02_Analisis/alerts/alert_49wR7hXJhdJQ5Ji6S6gvQFBkNE7wS6EZL87pz2YSpump_2026-12-25_211228.json',encoding='utf-8'));d=d.get('49wR7hXJhdJQ5Ji6S6gvQFBkNE7wS6EZL87pz2YSpump',d);p=mock.patch('time.time',return_value=1798233148);p.start();print(m.SCORING_VERSION,m.score_token(d['token'],d.get('dexscreener')))"
  ```

- **Regenerar este dossier:** `python 04_Config/scripts/script_113_dossier_builder.py --mint 49wR7hXJhdJQ5Ji6S6gvQFBkNE7wS6EZL87pz2YSpump --chain solana --stdout`
- **Métrica dual de todas las alertas en sombra:** `python 04_Config/scripts/monitor_shadow.py`
- **Dossier:** versión 1.0 · armado 26/12/2026 01:23 UTC · modo live · huella de los datos de entrada (SHA-256 de `inputs` del .json): `654de53512470430…`
