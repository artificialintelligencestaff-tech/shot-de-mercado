# One Dollar Pilly ($1PILLY) — dossier

🎴 Memecoin en Solana (lanzada en pump.fun, migrada a pumpswap) · precio $0,0009775 · liquidez $66.529 · mcap $977.336 (al detectar)  
Detectado el 27/12/2026 02:05 UTC por: WS score alto, MCap > $100K, Volumen masivo (score 100, scorer 7.2.1+early-0.2)  
Cómo adquirirlo: Phantom → Jupiter · slippage 10%  
Ventana de la señal: hasta el 29/12/2026 02:05 UTC (< 48 h) · vigente: quedan 42,0 h  
Material educativo y documentación del método. No es asesoría financiera.  

---

## 🛒 1. Cómo adquirir $1PILLY

Estudio de cómo se adquiere $1PILLY, con los datos de su par.

**Ruta en Solana:** Phantom (https://phantom.app) o Solflare (https://solflare.com) → fondear con SOL o USDC → Jupiter (https://jup.ag) · alternativas: Raydium (https://raydium.io), Orca (https://www.orca.so)

La liquidez principal está en **pumpswap**; un agregador como Jupiter enruta la orden hacia ese pool.

Ruta por exchange centralizado: no cotiza en Binance ni en Coinbase (consulta 27/12/2026 08:07 UTC; CoinGecko sin ficha para este contrato).

### 1.1 Estudio de liquidez del par

| Momento | Pool principal | Liquidez (L) | Slippage sugerido | Impacto $100 | Impacto $1.000 | Impacto $10.000 | Orden con prima 1% | Orden con prima 3% |
|---|---|---|---|---|---|---|---|---|
| al detectar · 27/12/2026 02:05 UTC | pumpswap `2s3q4rG…Pji5` | $66.529 | 5% | 0,301% | 3,006% | 30,062% | $333 | $998 |
| consulta 27/12/2026 08:07 UTC | pumpswap `2s3q4rG…Pji5` | $1.616 | 10% | 12,376% | 123,761% | 1.237,608% | $8 | $24 |

Modelo: pool de producto constante sin comisiones, con la mitad de L del lado cotizado. La prima del precio promedio de ejecución sobre el spot es **2Δ/L**; el tamaño con prima x es **Δ = x·L/2**. Un agregador puede repartir la orden entre pools. Sin L conocida (bonding curve), el monto exacto lo muestra el DEX. Slippage por tramo de L [H, doc 24 §1.2].

### 1.2 Pasos

1. Instalar la wallet: Phantom (https://phantom.app) o Solflare (https://solflare.com)
2. Fondearla con SOL o USDC, comprados en Binance, Coinbase o Kraken y enviados a la dirección de la wallet. Dejar un resto de SOL para las comisiones de red
3. Conectar la wallet a Jupiter (https://jup.ag); la liquidez principal está en pumpswap
4. Pegar el mint y verificar que coincide carácter por carácter: `2qTro7ZyghAV1mGFVfboxtjBjSDwd32U6Pf69ThEpump`
5. Configurar el slippage: 10% (liquidez $1.616, consulta 27/12/2026 08:07 UTC)
6. Verificar el contrato en Solscan (https://solscan.io/token/2qTro7ZyghAV1mGFVfboxtjBjSDwd32U6Pf69ThEpump) y el par en DexScreener (https://dexscreener.com/solana/2s3q4rGCtwZju46dRbhrfum1CNfW4XseGEsk8k9FPji5); mint authority / freeze authority: revocada / revocada · holders 389 · top-10 99,76% (consulta 27/12/2026 08:07 UTC)
7. Ejecutar el swap
8. Confirmar la transacción en Solscan. Si el token no aparece en la wallet, agregarlo pegando el mint

### 1.3 Verificación previa

- Contrato en Solscan: https://solscan.io/token/2qTro7ZyghAV1mGFVfboxtjBjSDwd32U6Pf69ThEpump
- Par en DexScreener: https://dexscreener.com/solana/2s3q4rGCtwZju46dRbhrfum1CNfW4XseGEsk8k9FPji5
- Página del lanzamiento (pump.fun): https://pump.fun/coin/2qTro7ZyghAV1mGFVfboxtjBjSDwd32U6Pf69ThEpump
- Datos para comparar: mint authority / freeze authority: revocada / revocada · holders 389 · top-10 99,76% (consulta 27/12/2026 08:07 UTC)
- [P] enlaces de swap con el par precargado: pendientes de verificación manual de Dirección (doc 24 §1.5); hasta entonces, sitio oficial + mint para pegar

---

## 📊 2. Identificación del activo

| Campo | Valor | Fuente / momento |
|---|---|---|
| Nombre / symbol | One Dollar Pilly / $1PILLY | registro de la detección (trending) |
| Mint / contrato | `2qTro7ZyghAV1mGFVfboxtjBjSDwd32U6Pf69ThEpump` | registro de la detección |
| Chain / DEX / par | Solana / pumpswap / `2s3q4rGCtwZju46dRbhrfum1CNfW4XseGEsk8k9FPji5` | DexScreener, al detectar (9 par(es) en la consulta 27/12/2026 08:07 UTC) |
| Deployer | `3utYZ7Aqqqe5S2ohuGZsWefQKdPqqkHHzZnqJkPJUgvK` | RugCheck `creator` |
| Par creado | 26/12/2026 21:35 UTC | DexScreener `pairCreatedAt` |
| Edad del par al detectar / al alertar / ahora | 4,5 h / 4,5 h / 10,5 h | cálculo con `pairCreatedAt` |
| Mint / freeze authority | revocada / revocada | RugCheck y GoPlus, consulta 27/12/2026 08:07 UTC |
| Holders / top-10 | 389 / 99,76% | RugCheck `totalHolders` y suma de `topHolders[:10].pct`, consulta 27/12/2026 08:07 UTC |
| Holders efectivos del top-10 | 1,1 | (Σp)² / Σp² sobre el top-10 de RugCheck: 10 = los diez con el mismo peso; 1 = uno concentra todo |
| Liquidez bloqueada | pump_fun_amm 100% | RugCheck `markets[].lp.lpLockedPct`, consulta 27/12/2026 08:07 UTC |
| Etiquetas de RugCheck | «Low Liquidity» | RugCheck `risks[].name` (texto de la fuente), consulta 27/12/2026 08:07 UTC |
| Links | DexScreener: https://dexscreener.com/solana/2s3q4rGCtwZju46dRbhrfum1CNfW4XseGEsk8k9FPji5 · Solscan: https://solscan.io/token/2qTro7ZyghAV1mGFVfboxtjBjSDwd32U6Pf69ThEpump · pump.fun: https://pump.fun/coin/2qTro7ZyghAV1mGFVfboxtjBjSDwd32U6Pf69ThEpump · web: https://www.onedollarpilly.site/ · twitter: https://x.com/Pillythepilly | consulta 27/12/2026 08:07 UTC |

---

## 🧬 3. Naturaleza del activo

- **Tipo:** Memecoin (grupo a: memecoins micro-cap, doc 23) · origen: lanzada en pump.fun, migrada a pumpswap
- **Categoría / narrativa:** n/d (CoinGecko sin ficha para este contrato; sin narrativa en el registro curado)
- **Qué promete / qué representa:** sin descripción publicada (RugCheck `fileMeta.description` (metadata del token), consulta 27/12/2026 08:07 UTC)
- **Historia:**
  - Par creado el 26/12/2026 21:35 UTC (DexScreener `pairCreatedAt`).
  - Detectado el 27/12/2026 02:05 UTC, con el par a 4,5 h de creado: precio $0,0009775, mcap $977.336, liquidez $66.529.
  - Velas de 1 h de GeckoTerminal (11, desde 26/12/2026 21:00 UTC): apertura $0,00003323 · máximo $0,002432 (27/12/2026 01:00 UTC) · mínimo $0,000001378 (27/12/2026 05:00 UTC) · último cierre $0,000001416.
  - En la consulta 27/12/2026 08:07 UTC: precio $0,000001412, liquidez $1.616, FDV $1.413.

---

## 🔬 4. Método científico aplicado

**Score:** suma de componentes de `script_82.score_token`, recortada a 0–100. Registrado con el scorer **7.2.1+early-0.2**; vigente: **7.2.1**. Tabla de componentes: Anexo C del doc 24.

**Datos de entrada** (DexScreener vía script_82, al detectar: 27/12/2026 02:05 UTC):

| Dato | Valor |
|---|---|
| Precio | $0,0009775 |
| Liquidez | $66.529 |
| MCap | $977.336 |
| Volumen 24 h | $1.183.335 |
| Cambio 24 h | +3.471% |
| Cambio m5 / h1 | -12,6% / +45,0% |
| Volumen m5 / h1 | $11.556 / $361.917 |
| Trades m5 (compras / ventas) | 936 / 378 |
| Edad del par | 4,5 h |
| Score del feed (WS) | 79 |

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
| Score del feed | score WS × 0,3 | WS 79 × 0,3 | +23,6 |
| MCap | ≥ $100K | $977.336 | +15 |
| Volumen 24 h | ≥ $1M | $1.183.335 | +20 |
| Buy pressure m5 | > 60% (par maduro) | 71% | +25 |
| Volumen m5 | > $1K (par maduro) | $11.556 | +10 |
| Liquidez | ≥ $50K | $66.529 | +10 |
| Cambio 24 h | ≥ +50% | +3.471% | +10 |
| Sobrecompra | cambio 24 h > 500% con liq/mcap ≥ 3% | +3.471% · liq/mcap 6,8% | +0 |
| **Total** | recortado a 0–100 |  | **100** |

**Recalculado con el scorer vigente 7.2.1** sobre los mismos datos (reloj fijado en 2026-12-27T02:05:14+00:00, sin estado previo): **100** · motivos: WS score alto, MCap > $100K, Volumen masivo, Buy pressure >60%, Volumen activo m5 (>$1K), Liquidez decente, Pump 24h, SOBRECOMPRA MEDIA (>500%) + liq/mcap=6.8% >=3% (sin penalización).

**Población** (scorer 7.2.1, 02_Analisis/shadow_v4/_accumulated.json): 146 de 49.155 tokens analizados (0,30%) quedan ≥ 56. Con score 100, este activo queda en el percentil 99,9 de esa población.
**Baseline de la primaria:** 10,5% (tasa de la población sin filtro, doc 22 §1.1).

---

## ⏱️ 6. Vigencia estimada

- **Ventana operativa:** < 48 h desde 27/12/2026 02:05 UTC, hasta 29/12/2026 02:05 UTC · vigente: quedan 42,0 h.
- **Aceleración al detectar:** cambio m5 -12,6% · h1 +45,0% · h24 +3.471% · volumen m5/h1 0,03 · edad del par 4,5 h.
- **Precio de entrada** (alerta): $0,0009775.
- **Consulta 27/12/2026 08:07 UTC:** $0,000001412 (-99,9% vs la entrada).
- **Métrica dual de este activo:** n/d (sin consulta de velas).
- **Duración histórica de eventos similares** (aciertos primarios del legado v7.1, n = 38 de 75 con velas, medianas): máximo +113% · mínimo posterior -99,6% · último precio a 48 h -99,5%.

---

## 📚 7. Fuentes verificables

- **Registro de la detección:** `02_Analisis/alerts/alert_2qTro7ZyghAV1mGFVfboxtjBjSDwd32U6Pf69ThEpump_2026-12-27_020514.json` · blob `155379f95527657c67f222f74afa09f81b6d7c0d` · commit `71598e5` (2026-12-27T08:00:27Z)
- **Archivo de la corrida:** `01_Datos_Crudos/final_detection/detection_2026-12-27_015746.json` · blob `5656117dec6587714dbc6e9e3513f5ae4ea08058` · commit `71598e5` (2026-12-27T08:00:27Z)
- **Alerta:** `02_Analisis/alerts/_all_alerts.json`, timestamp `2026-12-27_020514`, status `active_tracking`.
- **Consultas:**
  - DexScreener (vía script_82): https://api.dexscreener.com/latest/dex/tokens/2qTro7ZyghAV1mGFVfboxtjBjSDwd32U6Pf69ThEpump · registro · 27/12/2026 02:05 UTC
  - DexScreener: https://api.dexscreener.com/latest/dex/tokens/2qTro7ZyghAV1mGFVfboxtjBjSDwd32U6Pf69ThEpump · HTTP 200 · 27/12/2026 08:07 UTC
  - RugCheck: https://api.rugcheck.xyz/v1/tokens/2qTro7ZyghAV1mGFVfboxtjBjSDwd32U6Pf69ThEpump/report · HTTP 200 · 27/12/2026 08:07 UTC
  - GoPlus: https://api.gopluslabs.io/api/v1/solana/token_security?contract_addresses=2qTro7ZyghAV1mGFVfboxtjBjSDwd32U6Pf69ThEpump · HTTP 200 · 27/12/2026 08:07 UTC
  - GeckoTerminal (velas 1 h): https://api.geckoterminal.com/api/v2/networks/solana/pools/2s3q4rGCtwZju46dRbhrfum1CNfW4XseGEsk8k9FPji5/ohlcv/hour?limit=1000 · HTTP 200 · 27/12/2026 08:07 UTC
  - CoinGecko (ficha por contrato): https://api.coingecko.com/api/v3/coins/solana/contract/2qTro7ZyghAV1mGFVfboxtjBjSDwd32U6Pf69ThEpump · HTTP 404 · 27/12/2026 08:07 UTC
- **Consistencia entre fuentes** (diferencia relativa):
  - Liquidez DexScreener vs RugCheck: $1.616 vs $1.675 → 3,50%
  - Precio DexScreener vs último cierre 1 h de GeckoTerminal: $0,000001412 vs $0,000001416 → 0,25%
- **Auditar el score** (desde la raíz del repo; reloj fijado en el momento de la detección):

  ```bash
  python -c "import json,importlib.util as u;from unittest import mock;s=u.spec_from_file_location('s82','04_Config/scripts/script_82_final_detection.py');m=u.module_from_spec(s);s.loader.exec_module(m);d=json.load(open('02_Analisis/alerts/alert_2qTro7ZyghAV1mGFVfboxtjBjSDwd32U6Pf69ThEpump_2026-12-27_020514.json',encoding='utf-8'));d=d.get('2qTro7ZyghAV1mGFVfboxtjBjSDwd32U6Pf69ThEpump',d);p=mock.patch('time.time',return_value=1798337114);p.start();print(m.SCORING_VERSION,m.score_token(d['token'],d.get('dexscreener')))"
  ```

- **Regenerar este dossier:** `python 04_Config/scripts/script_113_dossier_builder.py --mint 2qTro7ZyghAV1mGFVfboxtjBjSDwd32U6Pf69ThEpump --chain solana --stdout`
- **Métrica dual de todas las alertas en sombra:** `python 04_Config/scripts/monitor_shadow.py`
- **Dossier:** versión 1.0 · armado 27/12/2026 08:07 UTC · modo live · huella de los datos de entrada (SHA-256 de `inputs` del .json): `0fe7bc6aa1d3dd11…`
