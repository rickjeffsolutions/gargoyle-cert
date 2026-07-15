# Changelog

All notable changes to GargoyleCert will be documented in this file.

Format loosely follows Keep a Changelog. I say loosely because sometimes I forget and just write what I remember at midnight.

---

## [1.9.4] - 2026-07-15

### Fixed
- Correção crítica no parser de cadeia de certificados quando o intermediário está ausente — estava quebrando silenciosamente, zero logs, zero erros. Encontrei isso às 2h da manhã depois de Reza abrir um ticket gritando que prod estava caindo. (#GC-441)
- Fixed renewal window calculation off-by-one that caused certs expiring on the 1st of month to get skipped. Seriously how did this survive 8 months. // пока не трогай это
- `verify_chain()` now actually propagates the root CA bundle instead of just... not doing that. Legacy behavior preserved behind `GARGOYLE_COMPAT=1` env flag for anyone who somehow depended on broken behavior (you know who you are)
- Revoked cert check was hitting the OCSP endpoint 3x per request because someone (me, it was me) put the call inside the retry loop instead of outside. Desculpa, pessoal.
- Горькая правда: the SANs validator was stripping trailing dots from FQDNs before comparison. This broke wildcard matching for ~12% of enterprise domains. See #GC-438, blocked since March 14, finally fixed.

### Compliance Updates
- Updated CRL distribution point logic to align with RFC 5280 §6.3.3 — was previously ignoring the `onlySomeReasons` field entirely. Probably fine for 99% of users but the Norwegian banking client flagged it so here we are
- Added support for ETSI EN 319 412-2 `qcStatements` extension parsing (basic, not full validation yet — TODO: ask Dmitri about the full QC path, he had notes from the eIDAS workshop)
- CAA record lookup now respects `issuewild` separately from `issue` — was treating them as equivalent before. Fixed. // why does this work now honestly
- Revoked intermediate CA list bumped to 2026-Q2 bundle. The old list had 3 CAs that were revoked in January and we just... didn't notice. CR-2291.

### Internal Tooling
- `scripts/batch_renew.py` no longer crashes when the renewal queue is empty. It was throwing a `KeyError` on `queue['next']` instead of just returning early. Простая ошибка, стыдно.
- Adicionei logs estruturados no módulo de agendamento — antes era só `print()` em todo lugar, impossível de debugar em produção
- Build pipeline now caches intermediate cert objects between validation passes — cuts avg validation time from ~340ms to ~90ms on our test corpus. Not scientific, just what I measured locally at like 1am last Tuesday
- Removed the old `legacy_pem_loader.py` — это было там с 2021 года, никто не использовал. If you need it, it's in git history, tag `pre-1.7-legacy`
- Added `--dry-run` flag to the renewal CLI. Should have existed from day one. (#GC-402 opened in February, finally got to it)
- `gargoyle-cert check` command now exits with code 2 on expiry warnings vs code 1 on hard errors. Breaks existing scripts that only check for non-zero. Known. Documented in README. Sorry not sorry, the old behavior was semantically wrong.

### Notes
<!-- 2026-07-14: started this entry, got distracted, finished it the next morning. some of the "fixes" above were actually from last week. close enough -->
- Minimum Python bumped to 3.10. 3.9 support was causing me physical pain. If you're on 3.9 in 2026 we need to talk.
- Próxima versão vai ter suporte a CT log monitoring, se eu conseguir terminar antes do fim do mês

---

## [1.9.3] - 2026-06-02

### Fixed
- ECDSA P-384 signatures were being rejected intermittently on ARM builds due to endianness assumption in the raw byte comparison. Took 4 days to find. // я чуть не сошел с ума
- Cert pinning bypass when `strict=False` was too permissive — was falling back to system trust store without logging that it did so

### Changed
- Default OCSP timeout raised from 3s to 8s after multiple complaints from clients in regions with slow government CA infrastructure (you know the ones)
- `CertBundle.load_dir()` now sorts files before loading so bundle order is deterministic across platforms

---

## [1.9.2] - 2026-04-18

### Fixed
- Hotfix: PEM decoder choked on certificates with Windows-style CRLF line endings. Embarrassing. (#GC-419)
- Correção no cálculo de validade para certificados com timezone offset não-UTC no campo `notAfter`

### Added
- `gargoyle-cert lint` subcommand — basic static checks on cert configs before deploy. Very rough, more rules coming

---

## [1.9.1] - 2026-03-07

### Fixed
- Chain building failed silently when intermediate pool contained duplicate SKIs. Now raises `AmbiguousChainError` with details
- Несколько утечек памяти в парсере CRL при больших списках отзыва (>50k entries). Fixed by streaming instead of loading full CRL into memory

---

## [1.9.0] - 2026-01-29

### Added
- Multi-domain renewal batch support (finally)
- Plugin API for custom validation hooks — see `docs/plugins.md`
- Prometheus metrics endpoint (experimental, `--metrics-port`)

### Changed
- Rewrote the internal cert graph structure. Faster, cleaner, meaner. Incompatible with cached state from <1.9.0 — clear your `.gargoyle/cache/` on upgrade
- A cadeia de log foi completamente refatorada, agora usa structured logging por padrão

### Removed
- `GargoyleCert.from_legacy_config()` — deprecated since 1.6, gone now
- Python 3.8 support. It's 2026.

---

## [1.8.x and earlier]

Lost to time and a git history that I may have accidentally force-pushed over in November. There's a partial CHANGELOG_OLD.txt somewhere in the repo. Mikhail might have a copy. // JIRA-8827