# Geodnet (GEOD) — dossier multi-chain
🎴 Grupo e (5: categoría DePIN) · chain n/d · precio $0.196614 · mcap $148,167,379
Detectado 02/01/2027 16:03 UTC · score 73 (scoring mc-e-0.3, cobertura 0.80)
Ventana de la señal: < 48 h desde la detección.

━━━━━━━━━━━━━━━━━━━━━━━━━━━
## 🛒 CÓMO ADQUIRIR ESTE ACTIVO
━━━━━━━━━━━━━━━━━━━━━━━━━━━
Ruta por exchange centralizado (par confirmado en CoinGecko para este activo): Coinbase (https://www.coinbase.com/advanced-trade/spot/GEOD-USD)
1. Abrir cuenta en Coinbase (https://www.coinbase.com)
2. Depositar USDT o USD (transferencia, tarjeta o envío desde otra wallet)
3. Abrir el par: https://www.coinbase.com/advanced-trade/spot/GEOD-USD
4. Verificar que el activo es Geodnet (GEOD): https://www.coingecko.com/en/coins/geodnet
5. Elegir orden de mercado (ejecución inmediata) o límite (precio fijado)
6. Ejecutar la compra
7. Confirmar la operación en el historial de órdenes
8. Opcional, custodia propia: retirar a una wallet compatible con la red del activo

## 📊 Identificación
| Campo | Valor |
|---|---|
| Símbolo / nombre | GEOD / Geodnet |
| Id de CoinGecko | geodnet |
| Contrato | n/d |
| Chain | n/d |
| Categoría | depin |
| Volumen 24 h | $573,051 |
| Cambio 24 h / 7 d | 0.87005% / 4.3965% |

## 🔬 Método
- Evento medido: +20% antes de −15% en 48 h.
- Score = clip(50 + 50·D·M + ajuste, 0, 100); D = Σ wᵢ·sᵢ / Σ wᵢ sobre las componentes con dato; cobertura = Σ wᵢ con dato / 100 (doc 27 §4.1). Heurístico, no calibrado.
- Probabilidades: en validación para este grupo (medición propia, doc 27 §5.5).

## 🎯 Fundamento
| Componente | Valor | sᵢ | wᵢ | Fuente |
|---|---|---|---|---|
| Crecimiento de ingresos de red (fees 7d vs 30d) | ρ 1.70 | +1.00 | 30 | DefiLlama overview/fees |
| Divergencia ingresos vs precio | n/d | n/d | 20 | DefiLlama fees (sin colectar) |
| Dilución FDV/mcap | 1.22 | -0.18 | 20 | CoinGecko |
| Momentum de la categoría (24 h vs mediana de las 7) | +1.14 pp | +0.23 | 15 | CoinGecko coins/categories |
| Momentum vs categoría (7d) | +10.17 pp | +0.51 | 15 | CoinGecko |

**Total: 73** (umbral 56, cobertura 0.80)

## ⏱️ Vigencia
- < 48 h desde 02/01/2027 16:03 UTC.

## 📚 Fuentes
- CoinGecko / GeckoTerminal / DefiLlama vía script_114
- 02_Analisis/multichain/ (script_114) · lib_scoring_multichain v0.3
