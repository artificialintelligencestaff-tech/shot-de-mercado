# OriginTrail (TRAC) — dossier multi-chain
🎴 Grupo e (5: categoría DePIN) · chain n/d · precio $0.237348 · mcap $106,159,431
Detectado 25/12/2026 08:09 UTC · score 70 (scoring mc-e-0.3, cobertura 0.80)
Ventana de la señal: < 48 h desde la detección.

━━━━━━━━━━━━━━━━━━━━━━━━━━━
## 🛒 CÓMO ADQUIRIR ESTE ACTIVO
━━━━━━━━━━━━━━━━━━━━━━━━━━━
Ruta por exchange centralizado (par confirmado en CoinGecko para este activo): Coinbase (https://www.coinbase.com/advanced-trade/spot/TRAC-USD) · Kraken (https://pro.kraken.com/app/trade/TRAC-USD)
1. Abrir cuenta en Coinbase (https://www.coinbase.com) o Kraken (https://www.kraken.com)
2. Depositar USDT o USD (transferencia, tarjeta o envío desde otra wallet)
3. Abrir el par: https://www.coinbase.com/advanced-trade/spot/TRAC-USD
4. Verificar que el activo es OriginTrail (TRAC): https://www.coingecko.com/en/coins/origintrail
5. Elegir orden de mercado (ejecución inmediata) o límite (precio fijado)
6. Ejecutar la compra
7. Confirmar la operación en el historial de órdenes
8. Opcional, custodia propia: retirar a una wallet compatible con la red del activo

## 📊 Identificación
| Campo | Valor |
|---|---|
| Símbolo / nombre | TRAC / OriginTrail |
| Id de CoinGecko | origintrail |
| Contrato | n/d |
| Chain | n/d |
| Categoría | depin |
| Volumen 24 h | $11,378,975 |
| Cambio 24 h / 7 d | 11.70181% / 15.7554% |

## 🔬 Método
- Evento medido: +20% antes de −15% en 48 h.
- Score = clip(50 + 50·D·M + ajuste, 0, 100); D = Σ wᵢ·sᵢ / Σ wᵢ sobre las componentes con dato; cobertura = Σ wᵢ con dato / 100 (doc 27 §4.1). Heurístico, no calibrado.
- Probabilidades: en validación para este grupo (medición propia, doc 27 §5.5).

## 🎯 Fundamento
| Componente | Valor | sᵢ | wᵢ | Fuente |
|---|---|---|---|---|
| Actividad (vol/mcap vs categoría) [H: proxy de ingresos de red] | 0.1072 vs mediana 0.0334 | +1.00 | 30 | CoinGecko |
| Divergencia ingresos vs precio | n/d | n/d | 20 | DefiLlama fees (sin colectar) |
| Dilución FDV/mcap | 1.12 | -0.10 | 20 | CoinGecko |
| Momentum de la categoría (24 h vs mediana de las 7) | -1.77 pp | -0.35 | 15 | CoinGecko coins/categories |
| Momentum vs categoría (7d) | +13.40 pp | +0.67 | 15 | CoinGecko |

**Total: 70** (umbral 56, cobertura 0.80)

## ⏱️ Vigencia
- < 48 h desde 25/12/2026 08:09 UTC.

## 📚 Fuentes
- CoinGecko / GeckoTerminal / DefiLlama vía script_114
- 02_Analisis/multichain/ (script_114) · lib_scoring_multichain v0.3
