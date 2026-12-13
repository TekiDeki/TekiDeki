# CI Troubleshooting - note pentru viitor

## Problema
CI GitHub Actions `Unit Atlas integration tests` eșua consecutive (run #158, #159) pe `TekiDeki/TekiDeki`.

## Cauza radacina
`sitemap.xml` pe `https://tekideki.github.io/sitemap.xml` nu continea intrarile pentru tool-urile noi (JSON-Formatter, Base64-Encoder). Testul `tests/sitemap-index.cjs` verifica ca indexul sa aiba o intrare pentru fiecare tool gazduita si eșueva cu: "lipseste din sitemindex: ... - publicata, dar neanuntata".

## Solutia
1. Adauga intrarile lipsite in `/tmp/tkg-io/sitemap.xml` (clone al `TekiDeki/TekiDeki.github.io`, branch `main`).
2. Creeaza `sitemap.xml` in fiecare repo dedicat (ex. `JSON-Formatter/sitemap.xml`, `Base64-Encoder/sitemap.xml`) cu URL-ul canonical al tool-ului.
3. Push in toate cele trei repo-uri (`TekiDeki/TekiDeki`, repo-ul dedicat, `TekiDeki.github.io`).
4. Re-declanseaza CI (re-run de pe pagina Actions sau push nou pe `main`).

## Verificare local
```
node tests/sitemap-index.cjs    # trebuie sa raporteze 0 esuate
python3 scripts/build-tools.py --check
node tests/tools-registry.cjs
node tests/redirects.cjs
```

## Observatie
Testele Playwright (`unit-atlas.cjs`, `tools-registry.cjs`) nu ruleaza local in sandbox (lipsește `libnspr4`), dar trec pe GitHub Actions. Verificarea locala posibila e doar `sitemap-index.cjs`, `build-tools.py --check`, `redirects.cjs`.
# CI re-trigger: Color Picker sitemap now deployed
# CI re-trigger: 53 tools sitemap fully propagated
