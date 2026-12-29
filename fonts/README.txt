Fonts on tandemyoung.com
========================

Both families are licensed under the SIL Open Font License 1.1. The licence
text and copyright notices ship with the files:

  OFL-EBGaramond.txt     EB Garamond 1.003 (Georg Duffner, Octavio Pardo),
                         google/fonts OFL.txt, verbatim.
  OFL-SourceSerif4.txt   Source Serif 4 4.004 (Adobe; Frank Griesshammer):
                         the copyright and trademark notices embedded in the
                         shipped files, the notices from adobe-fonts/
                         source-serif's LICENSE.md and google/fonts' OFL.txt,
                         then the licence text from LICENSE.md, verbatim.


eb-garamond-latin-wght-normal.woff2, eb-garamond-latin-wght-italic.woff2
source-serif-4-latin-opsz-normal.woff2, source-serif-4-latin-opsz-italic.woff2

  Variable "latin" subsets (Google Fonts builds, as distributed by
  Fontsource), redistributed unchanged.


eb-garamond-symbols-wght-normal.woff2
source-serif-4-symbols-opsz-normal.woff2

  Supplements holding only ← → ≈ ≠ ≤ ≥ (U+2190, U+2192, U+2248, U+2260,
  U+2264, U+2265), which the latin subsets leave out. The site uses ← → ≈;
  ≠ ≤ ≥ are included in advance. css/styles.css loads them through
  unicode-range, so a page fetches one only when it contains one of these
  characters (the EB Garamond one is also preloaded, since every page has
  arrow links).

  Cut on 2026-12-17 with fontTools pyftsubset from the google/fonts
  variable TTFs of the same versions (google/fonts commit 731277002495):

    pyftsubset 'EBGaramond[wght].ttf' \
      --unicodes=U+2190,U+2192,U+2248,U+2260,U+2264,U+2265 \
      --flavor=woff2 --name-IDs='*'

  and the same for 'SourceSerif4[opsz,wght].ttf'.

  Source Serif 4 reserves the font name "Source", and the licence bars
  modified versions from using it. The Source Serif supplement is
  therefore named "TJY Text Symbols" in every font-name record. Its
  manufacturer (nameID 8) and vendor URL (nameID 11) records are dropped
  and its OS/2 vendor ID is changed from ADBO to NONE, so it doesn't present
  itself as Adobe's. Its copyright, trademark, designer and licence records
  are unchanged.
