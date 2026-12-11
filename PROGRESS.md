# Market Regime & Volatility Radar - Progress

- [] **Phase 0 — GitHub Repo & Toolchain:** Install/verify Rust, create public MIT-licensed GitHub repo, `.gitignore`, Cargo Workspace (`quant-core`, `web-server`, `radar-cli`), branch workflow, and `PROGRESS.md`.
- []**Phase 1 — Rust Core & Raw Market API:** Domain structs, `thiserror` error types, raw `reqwest` + `serde` client for `^NSEI` and `^INDIAVIX` with retries/holiday handling, aligned daily log returns, and `cargo test` unit tests.
- []**Phase 2 — Hand-Coded Quant & XAI Engine (`quant-core`):** Rolling volatility, drawdown velocity, rolling Z-scores, Rescaled Range Hurst Exponent (validated on synthetic random walk & trend tests), GARCH(1,1) conditional variance, causal 3-state Gaussian HMM forward filter, and deterministic `trace.json` signal attribution.
- []**Phase 3 — Axum Backend & Free Gemini API Integration (`web-server`):** Axum 0.8 router, `Arc<AppState>`, `GET /health`, `GET /api/regime`, Askama 0.16 template wrapper, Gemini free-tier REST client using `.env` secrets, 5-second timeout, strict JSON-grounded prompting, HTTP 429 deterministic fallback, and `POST /chat` + `GET /why/{section}`.
- []**Phase 4 — Minimal UI/UX & HTMX Frontend:** Paper/Figma 3-block wireframe (Weather Hero Card, Chat Bar with starter chips, hidden "Why?" glass-box drawer), typography & accessible CSS, HTMX swaps + loading indicators, inline SVG sparkline & regime timeline bar, and non-finance user readability audit.
- []**Phase 5 — Daily Automation (`radar-cli` + GitHub Actions):** CLI binary that refreshes `data/latest_regime.json` with 1 cached daily Gemini summary, plus weekday GitHub Actions cron workflow (after NSE close).
- []**Phase 6 — Docker, Render Free Hosting & Public Open-Source Launch:** Multi-stage `Dockerfile` (<40 MB), local container smoke test, Render Free deployment with `GEMINI_API_KEY` env var, cold-start & 429 testing, SEBI non-advisory disclosure, `README.md` + `docs/MATH.md` + demo GIF, and `v0.1.0` public release.

## Engineering Logs
- 11/12/26 - Initial setup done.
-
