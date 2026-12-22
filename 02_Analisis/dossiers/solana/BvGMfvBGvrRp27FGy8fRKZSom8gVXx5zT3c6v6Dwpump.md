# Clanker (CLANKER) — dossier

🎴 Memecoin en Solana (lanzada en pump.fun, migrada a pumpswap) · precio $0,00009560 · liquidez $35.469 · mcap $95.587 (al detectar)  
Detectado el 22/12/2026 22:30 UTC por: WS score alto, MCap > $50K, Volumen masivo (score 100, scorer 7.2.1)  
Cómo adquirirlo: Phantom → Jupiter · slippage 10%  
Ventana de la señal: hasta el 24/12/2026 22:30 UTC (< 48 h) · vigente: quedan 48,0 h  
Material educativo y documentación del método. No es asesoría financiera.  

---

## 🛒 1. Cómo adquirir CLANKER

Estudio de cómo se adquiere CLANKER, con los datos de su par.

**Ruta en Solana:** Phantom (https://phantom.app) o Solflare (https://solflare.com) → fondear con SOL o USDC → Jupiter (https://jup.ag) · alternativas: Raydium (https://raydium.io), Orca (https://www.orca.so)

La liquidez principal está en **pumpswap**; un agregador como Jupiter enruta la orden hacia ese pool.

Ruta por exchange centralizado: no cotiza en Binance ni en Coinbase (consulta 22/12/2026 22:30 UTC; CoinGecko sin ficha para este contrato). Coinbase tiene un par CLANKER-USD, pero CoinGecko no lo vincula a este contrato (puede ser otro token con el mismo símbolo): no se enlaza.

### 1.1 Estudio de liquidez del par

| Momento | Pool principal | Liquidez (L) | Slippage sugerido | Impacto $100 | Impacto $1.000 | Impacto $10.000 | Orden con prima 1% | Orden con prima 3% |
|---|---|---|---|---|---|---|---|---|
| al detectar · 22/12/2026 22:30 UTC | pumpswap `2xsduna…U2G8` | $35.469 | 10% | 0,564% | 5,639% | 56,388% | $177 | $532 |
| consulta 22/12/2026 22:30 UTC | pumpswap `2xsduna…U2G8` | $35.469 | 10% | 0,564% | 5,639% | 56,388% | $177 | $532 |

Modelo: pool de producto constante sin comisiones, con la mitad de L del lado cotizado. La prima del precio promedio de ejecución sobre el spot es **2Δ/L**; el tamaño con prima x es **Δ = x·L/2**. Un agregador puede repartir la orden entre pools. Sin L conocida (bonding curve), el monto exacto lo muestra el DEX. Slippage por tramo de L [H, doc 24 §1.2].

### 1.2 Pasos

1. Instalar la wallet: Phantom (https://phantom.app) o Solflare (https://solflare.com)
2. Fondearla con SOL o USDC, comprados en Binance, Coinbase o Kraken y enviados a la dirección de la wallet. Dejar un resto de SOL para las comisiones de red
3. Conectar la wallet a Jupiter (https://jup.ag); la liquidez principal está en pumpswap
4. Pegar el mint y verificar que coincide carácter por carácter: `BvGMfvBGvrRp27FGy8fRKZSom8gVXx5zT3c6v6Dwpump`
5. Configurar el slippage: 10% (liquidez $35.469, consulta 22/12/2026 22:30 UTC)
6. Verificar el contrato en Solscan (https://solscan.io/token/BvGMfvBGvrRp27FGy8fRKZSom8gVXx5zT3c6v6Dwpump) y el par en DexScreener (https://dexscreener.com/solana/2xsdunaTFkMXMP4JAFHMLvcDU5qVh1cytmjjeP1hU2G8); mint authority / freeze authority: revocada / revocada · holders 6.742 · top-10 25,23% (consulta 22/12/2026 22:30 UTC)
7. Ejecutar el swap
8. Confirmar la transacción en Solscan. Si el token no aparece en la wallet, agregarlo pegando el mint

### 1.3 Verificación previa

- Contrato en Solscan: https://solscan.io/token/BvGMfvBGvrRp27FGy8fRKZSom8gVXx5zT3c6v6Dwpump
- Par en DexScreener: https://dexscreener.com/solana/2xsdunaTFkMXMP4JAFHMLvcDU5qVh1cytmjjeP1hU2G8
- Página del lanzamiento (pump.fun): https://pump.fun/coin/BvGMfvBGvrRp27FGy8fRKZSom8gVXx5zT3c6v6Dwpump
- Datos para comparar: mint authority / freeze authority: revocada / revocada · holders 6.742 · top-10 25,23% (consulta 22/12/2026 22:30 UTC)
- [P] enlaces de swap con el par precargado: pendientes de verificación manual de Dirección (doc 24 §1.5); hasta entonces, sitio oficial + mint para pegar

---

## 📊 2. Identificación del activo

| Campo | Valor | Fuente / momento |
|---|---|---|
| Nombre / symbol | Clanker / CLANKER | registro de la detección (trending) |
| Mint / contrato | `BvGMfvBGvrRp27FGy8fRKZSom8gVXx5zT3c6v6Dwpump` | registro de la detección |
| Chain / DEX / par | Solana / pumpswap / `2xsdunaTFkMXMP4JAFHMLvcDU5qVh1cytmjjeP1hU2G8` | DexScreener, al detectar (3 par(es) en la consulta 22/12/2026 22:30 UTC) |
| Deployer | `ZXezTa6K1KEtbZwodqu6ScPWraVVdu1Y1AjotR5se5p` | RugCheck `creator` |
| Par creado | 21/12/2026 23:22 UTC | DexScreener `pairCreatedAt` |
| Edad del par al detectar / al alertar / ahora | 23,1 h / 23,1 h / 23,1 h | cálculo con `pairCreatedAt` |
| Mint / freeze authority | revocada / revocada | RugCheck y GoPlus, consulta 22/12/2026 22:30 UTC |
| Holders / top-10 | 6.742 / 25,23% | RugCheck `totalHolders` y suma de `topHolders[:10].pct`, consulta 22/12/2026 22:30 UTC |
| Holders efectivos del top-10 | 1,7 | (Σp)² / Σp² sobre el top-10 de RugCheck: 10 = los diez con el mismo peso; 1 = uno concentra todo |
| Liquidez bloqueada | pump_fun_amm 61% | RugCheck `markets[].lp.lpLockedPct`, consulta 22/12/2026 22:30 UTC |
| Etiquetas de RugCheck | ninguna | RugCheck `risks[].name` (texto de la fuente), consulta 22/12/2026 22:30 UTC |
| Links | DexScreener: https://dexscreener.com/solana/2xsdunaTFkMXMP4JAFHMLvcDU5qVh1cytmjjeP1hU2G8 · Solscan: https://solscan.io/token/BvGMfvBGvrRp27FGy8fRKZSom8gVXx5zT3c6v6Dwpump · pump.fun: https://pump.fun/coin/BvGMfvBGvrRp27FGy8fRKZSom8gVXx5zT3c6v6Dwpump · web: https://clankermemes.fun · twitter: https://x.com/ClankerMemeSOL | consulta 22/12/2026 22:30 UTC |

---

## 🧬 3. Naturaleza del activo

- **Tipo:** Memecoin (grupo a: memecoins micro-cap, doc 23) · origen: lanzada en pump.fun, migrada a pumpswap
- **Categoría / narrativa:** n/d (CoinGecko sin ficha para este contrato; sin narrativa en el registro curado)
- **Qué promete / qué representa:** sin descripción publicada (RugCheck `fileMeta.description` (metadata del token), consulta 22/12/2026 22:30 UTC)
- **Historia:**
  - Par creado el 21/12/2026 23:22 UTC (DexScreener `pairCreatedAt`).
  - Detectado el 22/12/2026 22:30 UTC, con el par a 23,1 h de creado: precio $0,00009560, mcap $95.587, liquidez $35.469.
  - Velas de 1 h de GeckoTerminal (24, desde 21/12/2026 23:00 UTC): apertura $0,00006582 · máximo $0,001527 (22/12/2026 18:00 UTC) · mínimo $0,00003207 (22/12/2026 20:00 UTC) · último cierre $0,00009690.
  - En la consulta 22/12/2026 22:30 UTC: precio $0,00009560, liquidez $35.469, FDV $95.587.

---

## 🔬 4. Método científico aplicado

**Score:** suma de componentes de `script_82.score_token`, recortada a 0–100. Registrado con el scorer **7.2.1**; vigente: **7.2.1**. Tabla de componentes: Anexo C del doc 24.

**Datos de entrada** (DexScreener vía script_82, al detectar: 22/12/2026 22:30 UTC):

| Dato | Valor |
|---|---|
| Precio | $0,00009560 |
| Liquidez | $35.469 |
| MCap | $95.587 |
| Volumen 24 h | $2.736.964 |
| Cambio 24 h | +44% |
| Cambio m5 / h1 | +3,1% / +0,6% |
| Volumen m5 / h1 | $2.580 / $40.900 |
| Trades m5 (compras / ventas) | 213 / 167 |
| Edad del par | 23,1 h |
| Score del feed (WS) | 72 |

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
| Score del feed | score WS × 0,3 | WS 72 × 0,3 | +21,5 |
| MCap | ≥ $50K | $95.587 | +10 |
| Volumen 24 h | ≥ $1M | $2.736.964 | +20 |
| Buy pressure m5 | > 55% (par maduro) | 56% | +15 |
| Momentum | m5 > 0 y h1 > 0 (par maduro) | m5 +3,1% · h1 +0,6% | +20 |
| Volumen m5 | > $1K (par maduro) | $2.580 | +10 |
| Liquidez | ≥ $20K | $35.469 | +5 |
| Cambio 24 h | ≥ +20% | +44% | +5 |
| **Total** | recortado a 0–100 |  | **100** |

**Recalculado con el scorer vigente 7.2.1** sobre los mismos datos (reloj fijado en 2026-12-22T22:30:22+00:00, sin estado previo): **100** · motivos: WS score alto, MCap > $50K, Volumen masivo, Buy pressure >55%, Momentum corto+medio positivo, Volumen activo m5 (>$1K), Liquidez mínima, Subida 24h.

**Población** (scorer 7.2.1, 02_Analisis/shadow_v4/_accumulated.json): 142 de 48.748 tokens analizados (0,29%) quedan ≥ 56. Con score 100, este activo queda en el percentil 99,9 de esa población.
**Baseline de la primaria:** 10,5% (tasa de la población sin filtro, doc 22 §1.1).

---

## ⏱️ 6. Vigencia estimada

- **Ventana operativa:** < 48 h desde 22/12/2026 22:30 UTC, hasta 24/12/2026 22:30 UTC · vigente: quedan 48,0 h.
- **Aceleración al detectar:** cambio m5 +3,1% · h1 +0,6% · h24 +44% · volumen m5/h1 0,06 · edad del par 23,1 h.
- **Precio de entrada** (alerta): $0,00009560.
- **Consulta 22/12/2026 22:30 UTC:** $0,00009560 (+0,0% vs la entrada).
- **Métrica dual de este activo:** n/d (sin consulta de velas).
- **Duración histórica de eventos similares** (aciertos primarios del legado v7.1, n = 38 de 75 con velas, medianas): máximo +113% · mínimo posterior -99,6% · último precio a 48 h -99,5%.

---

## 📚 7. Fuentes verificables

- **Registro de la detección:** `02_Analisis/alerts/alert_BvGMfvBGvrRp27FGy8fRKZSom8gVXx5zT3c6v6Dwpump_2026-12-22_223033.json` · blob `da23c27d04fba6dc0e90259e080e0a0ebbab8d78` · commit pendiente (archivo sin commitear)
- **Archivo de la corrida:** `01_Datos_Crudos/final_detection/detection_2026-12-22_222518.json` · blob `e9dcc395645a9df622fdeda589c26ff1022b68cb` · commit pendiente (archivo sin commitear)
- **Alerta:** `02_Analisis/alerts/_all_alerts.json`, timestamp `2026-12-22_223033`, status `active_tracking`.
- **Consultas:**
  - DexScreener (vía script_82): https://api.dexscreener.com/latest/dex/tokens/BvGMfvBGvrRp27FGy8fRKZSom8gVXx5zT3c6v6Dwpump · registro · 22/12/2026 22:30 UTC
  - DexScreener: https://api.dexscreener.com/latest/dex/tokens/BvGMfvBGvrRp27FGy8fRKZSom8gVXx5zT3c6v6Dwpump · HTTP 200 · 22/12/2026 22:30 UTC
  - RugCheck: https://api.rugcheck.xyz/v1/tokens/BvGMfvBGvrRp27FGy8fRKZSom8gVXx5zT3c6v6Dwpump/report · HTTP 200 · 22/12/2026 22:30 UTC
  - GoPlus: https://api.gopluslabs.io/api/v1/solana/token_security?contract_addresses=BvGMfvBGvrRp27FGy8fRKZSom8gVXx5zT3c6v6Dwpump · HTTP 200 · 22/12/2026 22:30 UTC
  - GeckoTerminal (velas 1 h): https://api.geckoterminal.com/api/v2/networks/solana/pools/2xsdunaTFkMXMP4JAFHMLvcDU5qVh1cytmjjeP1hU2G8/ohlcv/hour?limit=1000 · HTTP 200 · 22/12/2026 22:30 UTC
  - CoinGecko (ficha por contrato): https://api.coingecko.com/api/v3/coins/solana/contract/BvGMfvBGvrRp27FGy8fRKZSom8gVXx5zT3c6v6Dwpump · HTTP 404 · 22/12/2026 22:30 UTC
  - Binance (data-api): https://data-api.binance.vision/api/v3/exchangeInfo?symbol=CLANKERUSDT · HTTP 400 · 22/12/2026 22:30 UTC
  - Coinbase (API pública): https://api.exchange.coinbase.com/products/CLANKER-USD · HTTP 200 · 22/12/2026 22:30 UTC
- **Consistencia entre fuentes** (diferencia relativa):
  - Liquidez DexScreener vs RugCheck: $35.469 vs $35.142 → 0,92%
  - Precio DexScreener vs último cierre 1 h de GeckoTerminal: $0,00009560 vs $0,00009690 → 1,34%
- **Auditar el score** (desde la raíz del repo; reloj fijado en el momento de la detección):

  ```bash
  python -c "import json,importlib.util as u;from unittest import mock;s=u.spec_from_file_location('s82','04_Config/scripts/script_82_final_detection.py');m=u.module_from_spec(s);s.loader.exec_module(m);d=json.load(open('02_Analisis/alerts/alert_BvGMfvBGvrRp27FGy8fRKZSom8gVXx5zT3c6v6Dwpump_2026-12-22_223033.json',encoding='utf-8'));d=d.get('BvGMfvBGvrRp27FGy8fRKZSom8gVXx5zT3c6v6Dwpump',d);p=mock.patch('time.time',return_value=1797978622);p.start();print(m.SCORING_VERSION,m.score_token(d['token'],d.get('dexscreener')))"
  ```

- **Regenerar este dossier:** `python 04_Config/scripts/script_113_dossier_builder.py --mint BvGMfvBGvrRp27FGy8fRKZSom8gVXx5zT3c6v6Dwpump --chain solana --stdout`
- **Métrica dual de todas las alertas en sombra:** `python 04_Config/scripts/monitor_shadow.py`
- **Dossier:** versión 1.0 · armado 22/12/2026 22:30 UTC · modo live · huella de los datos de entrada (SHA-256 de `inputs` del .json): `f7d7de89749642e3…`
