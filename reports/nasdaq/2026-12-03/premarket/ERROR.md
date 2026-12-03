# Pre-market scan failed: 2026-12-03 (NASDAQ)

**Step:** 1-3, screening funnel (`python -m scanner.screen --session premarket`), two attempts.

**Error:** `KeyError: 'Test Issue'` in `scanner/universe.py` → `parse_nasdaqlisted`.

**Cause:** the universe source `https://www.nasdaqtrader.com/dynamic/SymDir/nasdaqlisted.txt`
returned an HTML bot-protection (Incapsula) page instead of the pipe-delimited symbol file, so the
parser found no `Test Issue` column. The FTP mirror (`ftp.nasdaqtrader.com`) is not reachable from
the run environment either.

**Effect:** no candidates, no analysis, no allocation. No new recommendations today; holdings in
`state/portfolio.json` are unchanged.

**Suggested fix (owner):** give the universe loader a fallback source, or make it detect a non-text
response and raise a clear error; or allow the run environment to reach the symbol directory.
