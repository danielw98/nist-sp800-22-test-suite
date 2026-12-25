# ROADMAP

## Ce este (și ce vrem să fie) site-ul

`prng-nist-tests.danielwagner.ro` are trei roluri:

1. **Prezentare** pentru materie - referatul despre testul spectral (DFT).
2. **Tool interactiv** cu API public utilizabil - rulezi orice test pe orice secvență.
3. **Tool de învățare** - explică testele NIST, cu vizualizări, exemple și cod.

## Stadiu actual

Suita NIST SP 800-22 este **completă: toate cele 15 teste sunt implementate și
validate** (față de exemplele publicate NIST și codul de referință `reference/sts`).
Arhitectura: un registru de teste + un runner generic + un API uniform
(`POST /api/run/{test}`) + un catalog web (`/tests`) cu o pagină didactică și
rulabilă per test. Testul spectral (DFT) rămâne tratat în profunzime (referat,
controverse, simulări, figuri).

Verdictul este dat acum prin **valoarea critică din distribuție** - statistica
comparată cu `z_{1-alpha/2}` (teste normale) sau `chi^2_{alpha,df}` (teste chi-pătrat),
cum ai citi dintr-un tabel statistic - cu valoarea p păstrată ca informație secundară.

Cele 15 teste: Frequency (Monobit), Frequency within a Block, Runs, Longest Run,
Binary Matrix Rank, Discrete Fourier Transform, Non-overlapping & Overlapping
Template Matching, Maurer's Universal, Linear Complexity, Serial, Approximate
Entropy, Cumulative Sums, Random Excursions + Variant.

## Amânat

- **`/sequences` pentru toate testele.** Azi pagina e doar DFT. La build, `nist_assess -t <id>` per test
  scrie `data-static/assess-all.json`, numai pentru testele unde secvențele scurte au sens statistic
  (cele grele cer fluxuri de cel puțin 1M biți); plus un selector de test și rulare live per fișier.
- **`/validation` pentru toate testele.** Azi pagina e doar DFT. `lib/validation-cases.ts` pe trei niveluri,
  din `tests/test_basic.cpp`: exemplele NIST exacte, instantanee (nivelul 1); cazuri fixate cu LCG
  (nivelul 2); cazuri de cel puțin 1M biți, nerulate automat (nivelul 3).
- **Opțiuni de API.** Intrare compactă `bitsHex`/base64 (de circa 8 ori mai puține date, deci bugetele de
  trafic ajung mai departe); limite de intrare per test (testele O(n) ieftine acceptă n mai mare decât
  DFT); un strat nginx `limit_req`; contoare de rate-limit persistate în SQLite; acordeon pentru meniul
  de teste pe mobil.

## Cum se adaugă un test

Vezi `docs/ADDING-A-TEST.md`. Pe scurt: un singur `src/<slug>_test.cpp` care
implementează `RandomnessTest`, o linie în `src/test_registry.cpp` și o linie în
`CMakeLists.txt`; pe web, doar comută `status: "implemented"` în `web/lib/tests.ts`.
Restul (runner, API, pagini, analiza de nivel 2) se reutilizează neschimbat.
