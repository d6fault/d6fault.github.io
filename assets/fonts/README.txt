Integral CF — web font drop-in
==============================

The display stack in styles.css already lists 'Integral CF' first, so the
licensed face is picked up as soon as it exists. Two ways to provide it:

1. LOCAL PREVIEW
   Install the licensed .otf on your machine. Browsers resolve font-family
   names against installed fonts, so the wordmark switches with no code change.

2. FOR DEPLOYMENT
   Put the licensed web fonts in this folder and paste this at the top of
   styles.css (adjust filenames to match what you buy):

     @font-face {
       font-family: 'Integral CF';
       src: url('assets/fonts/IntegralCF-Regular.otf') format('opentype');
       font-weight: 400;
       font-style: normal;
       font-display: swap;
     }
     @font-face {
       font-family: 'Integral CF';
       src: url('assets/fonts/IntegralCF-Bold.otf') format('opentype');
       font-weight: 700;
       font-style: normal;
       font-display: swap;
     }
     @font-face {
       font-family: 'Integral CF';
       src: url('assets/fonts/IntegralCF-ExtraBold.otf') format('opentype');
       font-weight: 800;
       font-style: normal;
       font-display: swap;
     }

   .woff2 works too and is smaller; swap the format() value to 'woff2'.

Why the Fontspring DEMO build is not used
-----------------------------------------
The files in ~/Downloads/Integral-CF.zip are demo builds:
  * every punctuation glyph renders as the word "DEMO"
  * lowercase maps to uppercase forms (caps only)
  * the Fontspring demo licence does not permit web embedding

Archivo Black (Google Fonts, SIL OFL) is the current stand-in. It matches the
weight and width closely and has real lowercase and punctuation.
