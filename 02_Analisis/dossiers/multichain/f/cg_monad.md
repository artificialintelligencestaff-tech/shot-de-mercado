# Monad (MON) — dossier multi-chain
🎴 Grupo f (6: L1/L2 o token nativo de una chain) · chain monad · precio $0.00861028 · mcap $223,383,424
Detectado 18/12/2026 20:22 UTC · score 63 (scoring mc-f-0.3, cobertura 1.00)
Ventana de la señal: < 48 h desde la detección.

━━━━━━━━━━━━━━━━━━━━━━━━━━━
## 🛒 CÓMO ADQUIRIR ESTE ACTIVO
━━━━━━━━━━━━━━━━━━━━━━━━━━━
Ruta por exchange centralizado (par confirmado en CoinGecko para este activo): Binance (https://www.binance.com/en/trade/MON_USDT) · Coinbase (https://www.coinbase.com/advanced-trade/spot/MON-USD) · Kraken (https://pro.kraken.com/app/trade/MON-USD)
1. Abrir cuenta en Binance (https://www.binance.com) o Coinbase (https://www.coinbase.com) o Kraken (https://www.kraken.com)
2. Depositar USDT o USD (transferencia, tarjeta o envío desde otra wallet)
3. Abrir el par: https://www.binance.com/en/trade/MON_USDT
4. Verificar que el activo es Monad (MON): https://www.coingecko.com/en/coins/monad
5. Elegir orden de mercado (ejecución inmediata) o límite (precio fijado)
6. Ejecutar la compra
7. Confirmar la operación en el historial de órdenes
8. Opcional, custodia propia: retirar a una wallet compatible con la red del activo

## 📊 Identificación
| Campo | Valor |
|---|---|
| Símbolo / nombre | MON / Monad |
| Id de CoinGecko | monad |
| Contrato | n/d |
| Chain | monad |
| Categoría | n/d |
| Volumen 24 h | $40,031,249 |
| Cambio 24 h / 7 d | 2.33618% / 31.634% |

## 🔬 Método
- Evento medido: +20% antes de −15% en 48 h.
- Score = clip(50 + 50·D·M + ajuste, 0, 100); D = Σ wᵢ·sᵢ / Σ wᵢ sobre las componentes con dato; cobertura = Σ wᵢ con dato / 100 (doc 27 §4.1). Heurístico, no calibrado.
- Probabilidades: en validación para este grupo (medición propia, doc 27 §5.5).

## 🎯 Fundamento
| Componente | Valor | sᵢ | wᵢ | Fuente |
|---|---|---|---|---|
| Momentum de TVL (g₇) | -0.0218 | -0.22 | 25 | DefiLlama historicalChainTvl |
| Aceleración de TVL (a₇) | +0.0655 | +1.00 | 15 | DefiLlama historicalChainTvl |
| Actividad DEX/TVL (ranking entre chains) | 0.058 · percentil 0.50 | +0.00 | 20 | DefiLlama overview/dexs |
| Fees/TVL anualizado (ranking entre chains) | 9.35% · percentil 0.17 | -0.67 | 15 | DefiLlama overview/fees |
| Momentum relativo vs ETH (7d) | +31.63% − ETH +3.79% = +27.85 pp | +1.00 | 25 | CoinGecko |

**Total: 63** (umbral 56, cobertura 1.00)

## ⏱️ Vigencia
- < 48 h desde 18/12/2026 20:22 UTC.

## 📚 Fuentes
- CoinGecko / GeckoTerminal / DefiLlama vía script_114
- 02_Analisis/multichain/ (script_114) · lib_scoring_multichain v0.3
