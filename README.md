# The World in One Day — 5 December 2026

A newspaper front page summing up Saturday 5 December 2026's world news, built for the make.fun competition `news-image-20261205`.

## The image

Masthead: **THE WORLD — SATURDAY 5 DECEMBER 2026**.

Lead story — **Hostages killed in Pakistan mine siege**: eight hostages die as troops storm the Reko Diq copper-gold mine camp; all seven gunmen killed.

Six further stories:

1. **US executes Fort Hood gunman** — Nidal Hasan dies by firing squad, the first US military execution in 65 years.
2. **F-16 down over Hormuz** — a US jet crashes near the strait; the pilot is rescued by drone boat.
3. **Tunnel fire kills 26 in China** — a truck blaze in a Fujian highway tunnel.
4. **Papua riots leave 62 dead** — two days of unrest across Indonesia.
5. **Blast at Russian nuclear centre** — five killed at the Sarov research site.
6. **China samples asteroid** — Tianwen-2 touches Kamo'oalewa, the smallest body ever sampled.

Also: Gambia votes for president · Trump names Mike Waltz press secretary · Markets slide as Bitcoin falls below $41,000.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` (Node 22, standard library only) writes the front page in `front-page.jpg` to `$MAKEFUN_OUTPUT_DIR/entry.png`, byte for byte, and verifies the copy (JPEG magic, 1 MiB cap, 1024×1024 cap). No network, no randomness: repeated runs produce identical output.
