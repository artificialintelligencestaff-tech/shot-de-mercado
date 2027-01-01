# Servicios Instalados y en Producción

*Este archivo se actualiza cuando Claude integra un servicio investigado por YIN.*

---

*Vacío — esperando primera integración.*

<!-- AUTO:sources -->
## Bots de fuentes (automático: bot_orchestrator)

| Bot | Estado | Ítems última corrida | Fuentes OK |
|---|---|---|---|
| `forums` | diseño | — | —/— |
| `github` | diseño | — | —/— |
| `rss` | atrasado | 28 | 10/11 |
| `telegram` | vacío | 0 | 15/15 |
| `telegram_b` | sin_datos | — | —/— |
| `web` | diseño | — | —/— |
| `x` | diseño | — | —/— |
| `x_influencers` | atrasado | 11 | 16/50 |
<!-- /AUTO:sources -->

<!-- AUTO:repair -->
## Reparaciones escaladas (automático: bot_self_repair)

- [P] 2026-12-29 `x_influencers` fuente caída 24 h (P-13: reemplazar) — cz_binance: 404 x13
- [P] 2026-12-31 `telegram` sin ítems hace más de 24 h — último ítem: 2026-12-29 08:46 UTC
- [P] 2026-12-31 `telegram` vacío con todas las fuentes OK (¿cambió el formato?) — 9 corridas sin ítems
- [P] 2026-12-31 `x_influencers` fuente caída 24 h (P-13: reemplazar) — mexc: 404 x7
- [P] 2026-12-31 `x_influencers` fuente caída 24 h (P-13: reemplazar) — solana: 404 x7
- [P] 2026-12-31 `x_influencers` fuente caída 24 h (P-13: reemplazar) — metadaoproject: 404 x7
- [P] 2026-12-31 `x_influencers` atraso repetido en 24 h — última corrida: 2026-12-31 21:32 UTC
<!-- /AUTO:repair -->
