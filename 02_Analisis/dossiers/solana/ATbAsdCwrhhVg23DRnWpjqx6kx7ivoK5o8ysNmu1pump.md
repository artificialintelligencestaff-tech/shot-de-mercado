# Bitcoin Inu (BITCOINU) — dossier

🎴 Memecoin en Solana (lanzada en pump.fun, migrada a pumpswap) · precio $0,0006833 · liquidez $60.903 · mcap $683.246 (al detectar)  
Detectado el 28/11/2026 18:43 UTC por: WS score muy alto, MCap > $100K, Volumen masivo (score 100, scorer 7.2.1)  
Cómo adquirirlo: Phantom → Jupiter · slippage 5%  
Ventana de la señal: hasta el 30/11/2026 18:43 UTC (< 48 h) · vigente: quedan 48,0 h  
Material educativo y documentación del método. No es asesoría financiera.  

---

## 🛒 1. Cómo adquirir BITCOINU

Estudio de cómo se adquiere BITCOINU, con los datos de su par.

**Ruta en Solana:** Phantom (https://phantom.app) o Solflare (https://solflare.com) → fondear con SOL o USDC → Jupiter (https://jup.ag) · alternativas: Raydium (https://raydium.io), Orca (https://www.orca.so)

La liquidez principal está en **pumpswap**; un agregador como Jupiter enruta la orden hacia ese pool.

Ruta por exchange centralizado: no cotiza en Binance ni en Coinbase (consulta 28/11/2026 18:44 UTC; CoinGecko sin ficha para este contrato).

### 1.1 Estudio de liquidez del par

| Momento | Pool principal | Liquidez (L) | Slippage sugerido | Impacto $100 | Impacto $1.000 | Impacto $10.000 | Orden con prima 1% | Orden con prima 3% |
|---|---|---|---|---|---|---|---|---|
| al detectar · 28/11/2026 18:43 UTC | pumpswap `G57CFXE…GoT7` | $60.903 | 5% | 0,328% | 3,284% | 32,839% | $305 | $914 |
| consulta 28/11/2026 18:44 UTC | pumpswap `G57CFXE…GoT7` | $59.624 | 5% | 0,335% | 3,354% | 33,543% | $298 | $894 |

Modelo: pool de producto constante sin comisiones, con la mitad de L del lado cotizado. La prima del precio promedio de ejecución sobre el spot es **2Δ/L**; el tamaño con prima x es **Δ = x·L/2**. Un agregador puede repartir la orden entre pools. Sin L conocida (bonding curve), el monto exacto lo muestra el DEX. Slippage por tramo de L [H, doc 24 §1.2].

### 1.2 Pasos

1. Instalar la wallet: Phantom (https://phantom.app) o Solflare (https://solflare.com)
2. Fondearla con SOL o USDC, comprados en Binance, Coinbase o Kraken y enviados a la dirección de la wallet. Dejar un resto de SOL para las comisiones de red
3. Conectar la wallet a Jupiter (https://jup.ag); la liquidez principal está en pumpswap
4. Pegar el mint y verificar que coincide carácter por carácter: `ATbAsdCwrhhVg23DRnWpjqx6kx7ivoK5o8ysNmu1pump`
5. Configurar el slippage: 5% (liquidez $59.624, consulta 28/11/2026 18:44 UTC)
6. Verificar el contrato en Solscan (https://solscan.io/token/ATbAsdCwrhhVg23DRnWpjqx6kx7ivoK5o8ysNmu1pump) y el par en DexScreener (https://dexscreener.com/solana/G57CFXEDFWpUSMyURZZsjYCKZykXrmU6CSxFZaoJGoT7); mint authority / freeze authority: revocada / revocada · holders n/d · top-10 n/d (consulta 28/11/2026 18:44 UTC)
7. Ejecutar el swap
8. Confirmar la transacción en Solscan. Si el token no aparece en la wallet, agregarlo pegando el mint

### 1.3 Verificación previa

- Contrato en Solscan: https://solscan.io/token/ATbAsdCwrhhVg23DRnWpjqx6kx7ivoK5o8ysNmu1pump
- Par en DexScreener: https://dexscreener.com/solana/G57CFXEDFWpUSMyURZZsjYCKZykXrmU6CSxFZaoJGoT7
- Página del lanzamiento (pump.fun): https://pump.fun/coin/ATbAsdCwrhhVg23DRnWpjqx6kx7ivoK5o8ysNmu1pump
- Datos para comparar: mint authority / freeze authority: revocada / revocada · holders n/d · top-10 n/d (consulta 28/11/2026 18:44 UTC)
- [P] enlaces de swap con el par precargado: pendientes de verificación manual de Dirección (doc 24 §1.5); hasta entonces, sitio oficial + mint para pegar

---

## 📊 2. Identificación del activo

| Campo | Valor | Fuente / momento |
|---|---|---|
| Nombre / symbol | Bitcoin Inu / BITCOINU | registro de la detección (trending) |
| Mint / contrato | `ATbAsdCwrhhVg23DRnWpjqx6kx7ivoK5o8ysNmu1pump` | registro de la detección |
| Chain / DEX / par | Solana / pumpswap / `G57CFXEDFWpUSMyURZZsjYCKZykXrmU6CSxFZaoJGoT7` | DexScreener, al detectar (2 par(es) en la consulta 28/11/2026 18:44 UTC) |
| Deployer | n/d | n/d (fuente: RugCheck `creator`) |
| Par creado | 28/11/2026 04:47 UTC | DexScreener `pairCreatedAt` |
| Edad del par al detectar / al alertar / ahora | 13,9 h / 13,9 h / 14,0 h | cálculo con `pairCreatedAt` |
| Mint / freeze authority | revocada / revocada | GoPlus, consulta 28/11/2026 18:44 UTC |
| Holders / top-10 | n/d / n/d | RugCheck [P: sin consulta] |
| Holders efectivos del top-10 | n/d | (Σp)² / Σp² sobre el top-10 de RugCheck: 10 = los diez con el mismo peso; 1 = uno concentra todo |
| Liquidez bloqueada | n/d | RugCheck [P] |
| Etiquetas de RugCheck | n/d | RugCheck [P] |
| Links | DexScreener: https://dexscreener.com/solana/G57CFXEDFWpUSMyURZZsjYCKZykXrmU6CSxFZaoJGoT7 · Solscan: https://solscan.io/token/ATbAsdCwrhhVg23DRnWpjqx6kx7ivoK5o8ysNmu1pump · pump.fun: https://pump.fun/coin/ATbAsdCwrhhVg23DRnWpjqx6kx7ivoK5o8ysNmu1pump · web: https://thebitcoinu.site · twitter: https://x.com/thebtcinux | consulta 28/11/2026 18:44 UTC |

---

## 🧬 3. Naturaleza del activo

- **Tipo:** Memecoin (grupo a: memecoins micro-cap, doc 23) · origen: lanzada en pump.fun, migrada a pumpswap
- **Categoría / narrativa:** n/d (CoinGecko sin ficha para este contrato; sin narrativa en el registro curado)
- **Qué promete / qué representa:** sin descripción publicada (metadata sin consultar [P])
- **Historia:**
  - Par creado el 28/11/2026 04:47 UTC (DexScreener `pairCreatedAt`).
  - Detectado el 28/11/2026 18:43 UTC, con el par a 13,9 h de creado: precio $0,0006833, mcap $683.246, liquidez $60.903.
  - Velas de 1 h de GeckoTerminal (15, desde 28/11/2026 04:00 UTC): apertura $0,00005512 · máximo $0,002639 (28/11/2026 16:00 UTC) · mínimo $0,00003562 (28/11/2026 04:00 UTC) · último cierre $0,0006799.
  - En la consulta 28/11/2026 18:44 UTC: precio $0,0006553, liquidez $59.624, FDV $655.187.

---

## 🔬 4. Método científico aplicado

**Score:** suma de componentes de `script_82.score_token`, recortada a 0–100. Registrado con el scorer **7.2.1**; vigente: **7.2.1**. Tabla de componentes: Anexo C del doc 24.

**Datos de entrada** (DexScreener vía script_82, al detectar: 28/11/2026 18:43 UTC):

| Dato | Valor |
|---|---|
| Precio | $0,0006833 |
| Liquidez | $60.903 |
| MCap | $683.246 |
| Volumen 24 h | $2.387.421 |
| Cambio 24 h | +1.805% |
| Cambio m5 / h1 | -1,1% / -25,1% |
| Volumen m5 / h1 | $3.322 / $71.578 |
| Trades m5 (compras / ventas) | 451 / 320 |
| Edad del par | 13,9 h |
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
| Score del feed | score WS × 0,3 | WS 83 × 0,3 | +24,8 |
| MCap | ≥ $100K | $683.246 | +15 |
| Volumen 24 h | ≥ $1M | $2.387.421 | +20 |
| Buy pressure m5 | > 55% (par maduro) | 58% | +15 |
| Volumen m5 | > $1K (par maduro) | $3.322 | +10 |
| Liquidez | ≥ $50K | $60.903 | +10 |
| Cambio 24 h | ≥ +50% | +1.805% | +10 |
| Sobrecompra | cambio 24 h > 500% con liq/mcap ≥ 3% | +1.805% · liq/mcap 8,9% | +0 |
| **Total** | recortado a 0–100 |  | **100** |

**Recalculado con el scorer vigente 7.2.1** sobre los mismos datos (reloj fijado en 2026-11-28T18:43:25+00:00, sin estado previo): **100** · motivos: WS score muy alto, MCap > $100K, Volumen masivo, Buy pressure >55%, Volumen activo m5 (>$1K), Liquidez decente, Pump 24h, SOBRECOMPRA MEDIA (>500%) + liq/mcap=8.9% >=3% (sin penalización).

**Población** (scorer 7.2.1, 02_Analisis/shadow_v4/_accumulated.json): 114 de 47.780 tokens analizados (0,24%) quedan ≥ 56. Con score 100, este activo queda en el percentil 99,9 de esa población.
**Baseline de la primaria:** 10,5% (tasa de la población sin filtro, doc 22 §1.1).

---

## ⏱️ 6. Vigencia estimada

- **Ventana operativa:** < 48 h desde 28/11/2026 18:43 UTC, hasta 30/11/2026 18:43 UTC · vigente: quedan 48,0 h.
- **Aceleración al detectar:** cambio m5 -1,1% · h1 -25,1% · h24 +1.805% · volumen m5/h1 0,05 · edad del par 13,9 h.
- **Precio de entrada** (alerta): $0,0006833.
- **Consulta 28/11/2026 18:44 UTC:** $0,0006553 (-4,1% vs la entrada).
- **Métrica dual de este activo:** n/d (sin consulta de velas).
- **Duración histórica de eventos similares** (aciertos primarios del legado v7.1, n = 38 de 75 con velas, medianas): máximo +113% · mínimo posterior -99,6% · último precio a 48 h -99,5%.

---

## 📚 7. Fuentes verificables

- **Registro de la detección:** `02_Analisis/alerts/alert_ATbAsdCwrhhVg23DRnWpjqx6kx7ivoK5o8ysNmu1pump_2026-11-28_184335.json` · blob `1350e11fbc1cadf06d92d27cf905796ee883d5ee` · commit pendiente (archivo sin commitear)
- **Archivo de la corrida:** `01_Datos_Crudos/final_detection/detection_2026-11-28_183813.json` · blob `5ba3aafdcd64efb2f5a991e5a495ce5c92497061` · commit pendiente (archivo sin commitear)
- **Alerta:** `02_Analisis/alerts/_all_alerts.json`, timestamp `2026-11-28_184335`, status `active_tracking`.
- **Consultas:**
  - DexScreener (vía script_82): https://api.dexscreener.com/latest/dex/tokens/ATbAsdCwrhhVg23DRnWpjqx6kx7ivoK5o8ysNmu1pump · registro · 28/11/2026 18:43 UTC
  - DexScreener: https://api.dexscreener.com/latest/dex/tokens/ATbAsdCwrhhVg23DRnWpjqx6kx7ivoK5o8ysNmu1pump · HTTP 200 · 28/11/2026 18:44 UTC
  - RugCheck: https://api.rugcheck.xyz/v1/tokens/ATbAsdCwrhhVg23DRnWpjqx6kx7ivoK5o8ysNmu1pump/report · HTTP 400 · 28/11/2026 18:44 UTC
  - GoPlus: https://api.gopluslabs.io/api/v1/solana/token_security?contract_addresses=ATbAsdCwrhhVg23DRnWpjqx6kx7ivoK5o8ysNmu1pump · HTTP 200 · 28/11/2026 18:44 UTC
  - GeckoTerminal (velas 1 h): https://api.geckoterminal.com/api/v2/networks/solana/pools/G57CFXEDFWpUSMyURZZsjYCKZykXrmU6CSxFZaoJGoT7/ohlcv/hour?limit=1000 · HTTP 200 · 28/11/2026 18:44 UTC
  - CoinGecko (ficha por contrato): https://api.coingecko.com/api/v3/coins/solana/contract/ATbAsdCwrhhVg23DRnWpjqx6kx7ivoK5o8ysNmu1pump · HTTP 404 · 28/11/2026 18:44 UTC
  - Binance (data-api): https://data-api.binance.vision/api/v3/exchangeInfo?symbol=BITCOINUUSDT · HTTP 400 · 28/11/2026 18:44 UTC
  - Coinbase (API pública): https://api.exchange.coinbase.com/products/BITCOINU-USD · HTTP 404 · 28/11/2026 18:44 UTC
- **Consistencia entre fuentes** (diferencia relativa):
  - Precio DexScreener vs último cierre 1 h de GeckoTerminal: $0,0006553 vs $0,0006799 → 3,62%
- **Auditar el score** (desde la raíz del repo; reloj fijado en el momento de la detección):

  ```bash
  python -c "import json,importlib.util as u;from unittest import mock;s=u.spec_from_file_location('s82','04_Config/scripts/script_82_final_detection.py');m=u.module_from_spec(s);s.loader.exec_module(m);d=json.load(open('02_Analisis/alerts/alert_ATbAsdCwrhhVg23DRnWpjqx6kx7ivoK5o8ysNmu1pump_2026-11-28_184335.json',encoding='utf-8'));d=d.get('ATbAsdCwrhhVg23DRnWpjqx6kx7ivoK5o8ysNmu1pump',d);p=mock.patch('time.time',return_value=1795891405);p.start();print(m.SCORING_VERSION,m.score_token(d['token'],d.get('dexscreener')))"
  ```

- **Regenerar este dossier:** `python 04_Config/scripts/script_113_dossier_builder.py --mint ATbAsdCwrhhVg23DRnWpjqx6kx7ivoK5o8ysNmu1pump --chain solana --stdout`
- **Métrica dual de todas las alertas en sombra:** `python 04_Config/scripts/monitor_shadow.py`
- **Dossier:** versión 1.0 · armado 28/11/2026 18:44 UTC · modo live · huella de los datos de entrada (SHA-256 de `inputs` del .json): `c0a59df3390f02cb…`
