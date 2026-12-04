# ART-MIG-0001 – opětovná kontrola Foundation governance

2026-12-04: GitHub repository ID 1368319923 zůstalo po přejmenování zachováno.
Při přímém spuštění skriptu se výchozí adresa mění z calpq-os na art-docs.
GitHub Actions nadále používá GITHUB_REPOSITORY. Ochrana main, jméno rulesetu,
povinné kontroly, ověření pravidel a všechny release podmínky jsou beze změny.

Historické joby 103775960391 a 103775957877 dne 2026-09-13 skončily chybou
main is not protected. Issue #2 je uzavřené; aktuální ruleset 23367052 je aktivní.
Nové skutečné pull_request běhy 47427059363 a 47427059368 na původním HEAD
0ae2f229e2f8d25fe189db22d84ef1a9a55d6068 potvrdily všechny tři povinné kontroly.
Standardní merge stejného historického SHA byl přesto odmítnut HTTP 405 pro
M00 repository governance. Nový opravný commit vyžaduje vlastní kompletní CI.

Lokální kontrola původní revize: 10/10 Foundation skriptů a sad PASS,
včetně GNU sed kompatibility přes existující Colima VM.
Tento dokument nemění M00_RELEASE_DECISION (PENDING), release status BLOCKED,
feature development FROZEN ani produkční autoritu. Neuděluje výjimku z CI.
