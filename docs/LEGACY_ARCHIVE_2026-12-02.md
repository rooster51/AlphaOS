# AlphaOS legacy archive — 2026-12-02

Main snapshot: `5db7eb8b93ea3829cccb2f168f13b20c9e143647`
Archive branch: `archive/alphaos-legacy-2026-12-02`.
No production changes, database exports, secret exports, branch deletions or PR closures performed. Archive branch is not protected; tag creation unavailable through current connector. Open PR heads recorded below; original refs retained. This is a source-code checkpoint, not an external service backup.

| PR | Branch | Head SHA | Title |
|---|---|---|---|
| #124 | feat/navigation-consolidation-v1 | 1c111f06aafb3379c81c132db67530f79c08eea9 | Consolidate AlphaOS navigation around workspace and strategy research [skip netlify] |
| #121 | feat/market-playbook-v1 | 5990ac3746f938f35026ff5aa94135f12d7670f0 | Add Market Playbook v1 to Trading Workspace [skip netlify] |
| #102 | research/confirmed-opening-range | 2c146dbefcc24770eb87454268b60b360bb57d51 | Require confirmed candles for opening-range entry evidence [skip netlify] |
| #85 | freebuff/alphaos2-charts | a1061d7c11c2d1f5cd3b457ec6b220bfde172bc2 | Integrate Charting & AI into AlphaOS 2.0 Netlify frontend |
| #84 | freebuff/2283f25098dc44d8107a5b4d | 059e4cd7a09cbba36895554ac015adaded167e76 | Add standalone TradingView charting and evidence-grounded AI page |
| #81 | feature/verified-archive-window | e03f2cbe246b7d348c6003cbd9883ef71d1beada | Add verified read-only historical archive window coverage |
| #75 | feature/intraday-paper-validation | 0d17fb8b0359bc0af726756506b49f707eff9c5c | Add deterministic intraday options paper validation primitive |
| #69 | feature/entry-evidence-record | 7377e9eb4489068509ab36e608372ecc7960e46c | Add deterministic entry-evidence records for verified option structures |
| #68 | research/verified-quote-provenance | 9c79fcbd61a72796c37de6dcf63f4aeca58bb911 | Preserve verified contract and bid/ask provenance through structure research |
| #39 | fix/release1-candidate-details | 415cd27d6003027b541370527587e56c26b875d6 | Release 1: Expand candidate details on market research page |
| #38 | fix/release1-history-validation | 6e116ca1dfe790b32bba8c1cb89ce66a72058a3c | Release 1: declare Public history dependencies and verify configuration failure |
| #37 | fix/release1-safe-history-reasons | 8a36a49843a27a442153e8a67672d27b197f02c6 | Release 1: Safe Public history failure diagnostics |
| #36 | backend/release1-history-recovery | 81ce3f1c51ed90e082a03e5012f0aff31a520bbb | Release 1: Diagnose missing history and zero-candidate research |
| #35 | feature/historical-archive-evaluator-integration | 2fbbe5e146bb6e4993e5a9f2d6d87ee48c5d1f10 | Add historical archive option evaluation |
| #34 | strategy/shape-normalization-straddles | 1a4f8b988a6c6dc0931692e2fccb94deac598c36 | Recognize unlabeled long straddles and strangles in strategy comparisons |
| #33 | integration/canary-intraday-safety | d9b828758f07e066daac6a4b0805c117865e1a6f | Integrate opt-in collector canaries and session-safe intraday evaluation |
| #32 | research/intraday-session-integrity | e2bb6109c1adc7dcc81956f41251cfe8349c0d41 | Harden existing quoted intraday round trips with NYSE session integrity |
| #31 | collector/verified-canary-wiring | b2bd429b4c5db919b417e8cf942bb4f65cb222aa | Wire opt-in NVDA/IWM canary into existing intraday collector |
| #30 | research/expanded-symbol-collection-plan | 27a9812d61269f0c1fda347f26fd43a5c6fc1178 | Plan: guarded NVDA/IWM intraday archive expansion |
| #29 | research/market-contract-regression | b9c4f3be36e929e0052b1d118093d84243bde9e4 | Test: lock market research HTTP contract and capital gates |
| #28 | web/research-api-integration | c2d4645afdf2da361a2b8df6e7fc78f1d1864563 | Web: introduce read-only research API bridge |
| #26 | web/fail-closed-data-boundary | 6d025ad2ff93b46a3acfa1d554810e2bc165bfed | Web: fail closed on market evidence and remove production fixture candidates |
| #19 | feature/web-frontend-foundation | 2de3577433ab42ee974d99d1d2e16888ff6415d1 | AlphaOS website: Next.js frontend foundation (draft) |
| #18 | alphaos2/identity-readiness-gate | e7118435edfbe2c6407cc6ff91eee5a933545b49 | AlphaOS 2.0: isolated identity boundary and MCP readiness preflight |
| #11 | phase10c-trade-journal | 7755b7e2a7ff1fb48cb990025c5ff331f3510553 | Phase 10C: Trade journal and descriptive realized performance |
| #10 | phase10b-active-trade-monitor | 3e9455c8ba700b6f2359bad0041650ad6cd5de3f | Phase 10B: Active Trade Monitor with immutable entry evidence |
| #9 | phase10a-intraday-engine | c22366f6237e19a7d88196a1dc5f7f384edad004 | Phase 10A gate: explicit option quote coverage and intraday capability audit |
| #8 | phase9-index-support | 4ef8d5bb1487af1612d8be33cf53f2b2c3be7124 | Phase 9: direct SPX and XSP unified trade research |
| #7 | phase9-unified-trade-research | 92ed1104edd30d9077a3267332902e495cb9fe20 | Phase 9A: unified vertical research and symbol orchestration |
| #6 | fix/daily-archive-secret-diagnostic | c5365e40a6e810c41ee5da4582fa28de24cfab91 | Clarify missing Public API secret in daily archive |
| #5 | phase8-mcp | cd59c2c4026a9505ecd25e1976da241b2dc4c534 | Phase 8: read-only MCP research with quote freshness safeguards |
| #4 | phase7-research-api | 51289ce9f5455eae3c230088c07abc12cecadc08 | Phase 7: authenticated read-only AlphaOS research API |
