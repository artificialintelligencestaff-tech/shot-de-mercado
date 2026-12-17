# Souvenir Toy Drive (TOYS) — dossier

🎴 Memecoin en Solana (lanzada en pump.fun, migrada a pumpswap) · precio $0,0003819 · liquidez $53.940 · mcap $381.387 (al detectar)  
Detectado el 17/12/2026 09:13 UTC por: WS score alto, MCap > $100K, Volumen alto (score 90, scorer 7.2.1)  
Cómo adquirirlo: Phantom → Jupiter · slippage 5%  
Ventana de la señal: hasta el 19/12/2026 09:13 UTC (< 48 h) · vigente: quedan 48,0 h  
Material educativo y documentación del método. No es asesoría financiera.  

---

## 🛒 1. Cómo adquirir TOYS

Estudio de cómo se adquiere TOYS, con los datos de su par.

**Ruta en Solana:** Phantom (https://phantom.app) o Solflare (https://solflare.com) → fondear con SOL o USDC → Jupiter (https://jup.ag) · alternativas: Raydium (https://raydium.io), Orca (https://www.orca.so)

La liquidez principal está en **pumpswap**; un agregador como Jupiter enruta la orden hacia ese pool.

Ruta por exchange centralizado: no cotiza en Binance ni en Coinbase (consulta 17/12/2026 09:13 UTC; CoinGecko sin ficha para este contrato).

### 1.1 Estudio de liquidez del par

| Momento | Pool principal | Liquidez (L) | Slippage sugerido | Impacto $100 | Impacto $1.000 | Impacto $10.000 | Orden con prima 1% | Orden con prima 3% |
|---|---|---|---|---|---|---|---|---|
| al detectar · 17/12/2026 09:13 UTC | pumpswap `GXVxupp…n5mt` | $53.940 | 5% | 0,371% | 3,708% | 37,078% | $270 | $809 |
| consulta 17/12/2026 09:13 UTC | pumpswap `GXVxupp…n5mt` | $53.940 | 5% | 0,371% | 3,708% | 37,078% | $270 | $809 |

Modelo: pool de producto constante sin comisiones, con la mitad de L del lado cotizado. La prima del precio promedio de ejecución sobre el spot es **2Δ/L**; el tamaño con prima x es **Δ = x·L/2**. Un agregador puede repartir la orden entre pools. Sin L conocida (bonding curve), el monto exacto lo muestra el DEX. Slippage por tramo de L [H, doc 24 §1.2].

### 1.2 Pasos

1. Instalar la wallet: Phantom (https://phantom.app) o Solflare (https://solflare.com)
2. Fondearla con SOL o USDC, comprados en Binance, Coinbase o Kraken y enviados a la dirección de la wallet. Dejar un resto de SOL para las comisiones de red
3. Conectar la wallet a Jupiter (https://jup.ag); la liquidez principal está en pumpswap
4. Pegar el mint y verificar que coincide carácter por carácter: `Gw4Np728nu3buz8PUyDXVGawCiC6A5XoZvKQDsKzYb1M`
5. Configurar el slippage: 5% (liquidez $53.940, consulta 17/12/2026 09:13 UTC)
6. Verificar el contrato en Solscan (https://solscan.io/token/Gw4Np728nu3buz8PUyDXVGawCiC6A5XoZvKQDsKzYb1M) y el par en DexScreener (https://dexscreener.com/solana/GXVxuppbLpxn9L1qAXr4QXoQPeCUmuLaAoCAkeD8n5mt); mint authority / freeze authority: revocada / revocada · holders 2.613 · top-10 68,73% (consulta 17/12/2026 09:13 UTC)
7. Ejecutar el swap
8. Confirmar la transacción en Solscan. Si el token no aparece en la wallet, agregarlo pegando el mint

### 1.3 Verificación previa

- Contrato en Solscan: https://solscan.io/token/Gw4Np728nu3buz8PUyDXVGawCiC6A5XoZvKQDsKzYb1M
- Par en DexScreener: https://dexscreener.com/solana/GXVxuppbLpxn9L1qAXr4QXoQPeCUmuLaAoCAkeD8n5mt
- Página del lanzamiento (pump.fun): https://pump.fun/coin/Gw4Np728nu3buz8PUyDXVGawCiC6A5XoZvKQDsKzYb1M
- Datos para comparar: mint authority / freeze authority: revocada / revocada · holders 2.613 · top-10 68,73% (consulta 17/12/2026 09:13 UTC)
- [P] enlaces de swap con el par precargado: pendientes de verificación manual de Dirección (doc 24 §1.5); hasta entonces, sitio oficial + mint para pegar

---

## 📊 2. Identificación del activo

| Campo | Valor | Fuente / momento |
|---|---|---|
| Nombre / symbol | Souvenir Toy Drive / TOYS | registro de la detección (trending) |
| Mint / contrato | `Gw4Np728nu3buz8PUyDXVGawCiC6A5XoZvKQDsKzYb1M` | registro de la detección |
| Chain / DEX / par | Solana / pumpswap / `GXVxuppbLpxn9L1qAXr4QXoQPeCUmuLaAoCAkeD8n5mt` | DexScreener, al detectar (30 par(es) en la consulta 17/12/2026 09:13 UTC) |
| Deployer | `3TPGhRobxNDqS6NiHVkNP8c4PNgFv5dbQLX3sW24mxjV` | RugCheck `creator` |
| Par creado | 17/12/2026 05:46 UTC | DexScreener `pairCreatedAt` |
| Edad del par al detectar / al alertar / ahora | 3,4 h / 3,4 h / 3,4 h | cálculo con `pairCreatedAt` |
| Mint / freeze authority | revocada / revocada | RugCheck y GoPlus, consulta 17/12/2026 09:13 UTC |
| Holders / top-10 | 2.613 / 68,73% | RugCheck `totalHolders` y suma de `topHolders[:10].pct`, consulta 17/12/2026 09:13 UTC |
| Holders efectivos del top-10 | 1,8 | (Σp)² / Σp² sobre el top-10 de RugCheck: 10 = los diez con el mismo peso; 1 = uno concentra todo |
| Liquidez bloqueada | pump_fun_amm 100%; meteoraDlmm 0%; meteoraDlmm 0%; meteora_damm_v2 0% | RugCheck `markets[].lp.lpLockedPct`, consulta 17/12/2026 09:13 UTC |
| Etiquetas de RugCheck | «Single holder ownership», «High holder concentration» | RugCheck `risks[].name` (texto de la fuente), consulta 17/12/2026 09:13 UTC |
| Links | DexScreener: https://dexscreener.com/solana/GXVxuppbLpxn9L1qAXr4QXoQPeCUmuLaAoCAkeD8n5mt · Solscan: https://solscan.io/token/Gw4Np728nu3buz8PUyDXVGawCiC6A5XoZvKQDsKzYb1M · pump.fun: https://pump.fun/coin/Gw4Np728nu3buz8PUyDXVGawCiC6A5XoZvKQDsKzYb1M · web: https://souvenirtoydrive.com/ · web: https://thedepot.meme/d/souvenir-santa · twitter: https://x.com/SouvToyDrive | consulta 17/12/2026 09:13 UTC |

---

## 🧬 3. Naturaleza del activo

- **Tipo:** Memecoin (grupo a: memecoins micro-cap, doc 23) · origen: lanzada en pump.fun, migrada a pumpswap
- **Categoría / narrativa:** n/d (CoinGecko sin ficha para este contrato; sin narrativa en el registro curado)
- **Qué promete / qué representa:** sin descripción publicada (RugCheck `fileMeta.description` (metadata del token), consulta 17/12/2026 09:13 UTC)
- **Historia:**
  - Par creado el 17/12/2026 05:46 UTC (DexScreener `pairCreatedAt`).
  - Detectado el 17/12/2026 09:13 UTC, con el par a 3,4 h de creado: precio $0,0003819, mcap $381.387, liquidez $53.940.
  - Velas de 1 h de GeckoTerminal (5, desde 17/12/2026 05:00 UTC): apertura $0,00004557 · máximo $0,0003964 (17/12/2026 09:00 UTC) · mínimo $0,00004493 (17/12/2026 05:00 UTC) · último cierre $0,0003777.
  - En la consulta 17/12/2026 09:13 UTC: precio $0,0003819, liquidez $53.940, FDV $381.387.

---

## 🔬 4. Método científico aplicado

**Score:** suma de componentes de `script_82.score_token`, recortada a 0–100. Registrado con el scorer **7.2.1**; vigente: **7.2.1**. Tabla de componentes: Anexo C del doc 24.

**Datos de entrada** (DexScreener vía script_82, al detectar: 17/12/2026 09:13 UTC):

| Dato | Valor |
|---|---|
| Precio | $0,0003819 |
| Liquidez | $53.940 |
| MCap | $381.387 |
| Volumen 24 h | $515.224 |
| Cambio 24 h | +732% |
| Cambio m5 / h1 | +1,9% / +128,0% |
| Volumen m5 / h1 | $9.550 / $127.210 |
| Trades m5 (compras / ventas) | 151 / 250 |
| Edad del par | 3,4 h |
| Score del feed (WS) | 75 |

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

Desglose reconstruido desde los motivos registrados; suma 90 = score registrado 90 [V].

| Componente | Condición | Valor observado | Puntos |
|---|---|---|---|
| Score del feed | score WS × 0,3 | WS 75 × 0,3 | +22,5 |
| MCap | ≥ $100K | $381.387 | +15 |
| Volumen 24 h | ≥ $100K | $515.224 | +15 |
| Momentum | m5 > 0 y h1 > 0 (par maduro) | m5 +1,9% · h1 +128,0% | +20 |
| Edge temprano | edad < 4 h (par maduro) | edad 3,4 h | +8 |
| Volumen m5 | > $1K (par maduro) | $9.550 | +10 |
| Venta dominante | buy pressure < 40% con volumen m5 | 38% | -20 |
| Liquidez | ≥ $50K | $53.940 | +10 |
| Cambio 24 h | ≥ +50% | +732% | +10 |
| Sobrecompra | cambio 24 h > 500% con liq/mcap ≥ 3% | +732% · liq/mcap 14,1% | +0 |
| **Total** | recortado a 0–100 |  | **90** |

**Recalculado con el scorer vigente 7.2.1** sobre los mismos datos (reloj fijado en 2026-12-17T09:13:03+00:00, sin estado previo): **90** · motivos: WS score alto, MCap > $100K, Volumen alto, Momentum corto+medio positivo, Edge temprano (<4h), Volumen activo m5 (>$1K), Venta dominante (buy_pressure <40%), Liquidez decente, Pump 24h, SOBRECOMPRA MEDIA (>500%) + liq/mcap=14.1% >=3% (sin penalización).

**Población** (scorer 7.2.1, 02_Analisis/shadow_v4/_accumulated.json): 129 de 48.280 tokens analizados (0,27%) quedan ≥ 56. Con score 90, este activo queda en el percentil 99,8 de esa población.
**Baseline de la primaria:** 10,5% (tasa de la población sin filtro, doc 22 §1.1).

---

## ⏱️ 6. Vigencia estimada

- **Ventana operativa:** < 48 h desde 17/12/2026 09:13 UTC, hasta 19/12/2026 09:13 UTC · vigente: quedan 48,0 h.
- **Aceleración al detectar:** cambio m5 +1,9% · h1 +128,0% · h24 +732% · volumen m5/h1 0,08 · edad del par 3,4 h.
- **Precio de entrada** (alerta): $0,0003819.
- **Consulta 17/12/2026 09:13 UTC:** $0,0003819 (+0,0% vs la entrada).
- **Métrica dual de este activo:** n/d (sin consulta de velas).
- **Duración histórica de eventos similares** (aciertos primarios del legado v7.1, n = 38 de 75 con velas, medianas): máximo +113% · mínimo posterior -99,6% · último precio a 48 h -99,5%.

---

## 📚 7. Fuentes verificables

- **Registro de la detección:** `02_Analisis/alerts/alert_Gw4Np728nu3buz8PUyDXVGawCiC6A5XoZvKQDsKzYb1M_2026-12-17_091315.json` · blob `6d2853c87095344d0ef36e969fd40aab799c1a63` · commit pendiente (archivo sin commitear)
- **Archivo de la corrida:** `01_Datos_Crudos/final_detection/detection_2026-12-17_090754.json` · blob `e2a9f4fb6f342e010bd50c1221a3b08bc95b68e8` · commit pendiente (archivo sin commitear)
- **Alerta:** `02_Analisis/alerts/_all_alerts.json`, timestamp `2026-12-17_091315`, status `active_tracking`.
- **Consultas:**
  - DexScreener (vía script_82): https://api.dexscreener.com/latest/dex/tokens/Gw4Np728nu3buz8PUyDXVGawCiC6A5XoZvKQDsKzYb1M · registro · 17/12/2026 09:13 UTC
  - DexScreener: https://api.dexscreener.com/latest/dex/tokens/Gw4Np728nu3buz8PUyDXVGawCiC6A5XoZvKQDsKzYb1M · HTTP 200 · 17/12/2026 09:13 UTC
  - RugCheck: https://api.rugcheck.xyz/v1/tokens/Gw4Np728nu3buz8PUyDXVGawCiC6A5XoZvKQDsKzYb1M/report · HTTP 200 · 17/12/2026 09:13 UTC
  - GoPlus: https://api.gopluslabs.io/api/v1/solana/token_security?contract_addresses=Gw4Np728nu3buz8PUyDXVGawCiC6A5XoZvKQDsKzYb1M · HTTP 200 · 17/12/2026 09:13 UTC
  - GeckoTerminal (velas 1 h): https://api.geckoterminal.com/api/v2/networks/solana/pools/GXVxuppbLpxn9L1qAXr4QXoQPeCUmuLaAoCAkeD8n5mt/ohlcv/hour?limit=1000 · HTTP 200 · 17/12/2026 09:13 UTC
  - CoinGecko (ficha por contrato): https://api.coingecko.com/api/v3/coins/solana/contract/Gw4Np728nu3buz8PUyDXVGawCiC6A5XoZvKQDsKzYb1M · HTTP 404 · 17/12/2026 09:13 UTC
  - Binance (data-api): https://data-api.binance.vision/api/v3/exchangeInfo?symbol=TOYSUSDT · HTTP 400 · 17/12/2026 09:13 UTC
  - Coinbase (API pública): https://api.exchange.coinbase.com/products/TOYS-USD · HTTP 404 · 17/12/2026 09:13 UTC
- **Consistencia entre fuentes** (diferencia relativa):
  - Liquidez DexScreener vs RugCheck: $53.940 vs $59.431 → 9,24%
  - Precio DexScreener vs último cierre 1 h de GeckoTerminal: $0,0003819 vs $0,0003777 → 1,11%
- **Auditar el score** (desde la raíz del repo; reloj fijado en el momento de la detección):

  ```bash
  python -c "import json,importlib.util as u;from unittest import mock;s=u.spec_from_file_location('s82','04_Config/scripts/script_82_final_detection.py');m=u.module_from_spec(s);s.loader.exec_module(m);d=json.load(open('02_Analisis/alerts/alert_Gw4Np728nu3buz8PUyDXVGawCiC6A5XoZvKQDsKzYb1M_2026-12-17_091315.json',encoding='utf-8'));d=d.get('Gw4Np728nu3buz8PUyDXVGawCiC6A5XoZvKQDsKzYb1M',d);p=mock.patch('time.time',return_value=1797498783);p.start();print(m.SCORING_VERSION,m.score_token(d['token'],d.get('dexscreener')))"
  ```

- **Regenerar este dossier:** `python 04_Config/scripts/script_113_dossier_builder.py --mint Gw4Np728nu3buz8PUyDXVGawCiC6A5XoZvKQDsKzYb1M --chain solana --stdout`
- **Métrica dual de todas las alertas en sombra:** `python 04_Config/scripts/monitor_shadow.py`
- **Dossier:** versión 1.0 · armado 17/12/2026 09:13 UTC · modo live · huella de los datos de entrada (SHA-256 de `inputs` del .json): `05a5a9db3d9910e5…`
