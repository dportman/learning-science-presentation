# The Science of Learning

_Human Learning series &middot; presented by Danny Portman_

A 20-slide talk on the science of learning for engineers and data scientists — why passively reading docs/papers/talks is an inefficient way to learn, and the research-backed techniques (retrieval practice, spaced repetition, interleaving, deliberate practice, elaboration, dual coding) that actually work, with diagrams recreated from the original studies' data and a closing retrieval-practice quiz.

## View it

- **Live slides:** open [`index.html`](index.html) directly in any browser, or view it via GitHub Pages once enabled (Settings → Pages → deploy from `main`).
- **PDF handout:** [`Human-Learning-Danny-Portman.pdf`](Human-Learning-Danny-Portman.pdf).

## Controls

`←` / `→` or `Space` to navigate · `F` for fullscreen · swipe on touch devices · click a quiz card's "Show answer" button to reveal it.

## Regenerating the PDF

The PDF is a paginated print export of `index.html`, generated with headless Chrome:

```bash
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
  --headless=new --disable-gpu --window-size=1280,720 --no-pdf-header-footer \
  --print-to-pdf="Human-Learning-Danny-Portman.pdf" \
  --paperWidth=13.3333 --paperHeight=7.5 --no-margins \
  "file://$(pwd)/index.html"
```

## Sources

Full citations are on the References slide, including Dunlosky et al. (2013), Roediger & Karpicke (2006), Karpicke & Blunt (2011), Deslauriers et al. (2019), Cepeda et al. (2006), Rohrer & Taylor (2007), Ericsson, Krampe & Tesch-Römer (1993), Mueller & Oppenheimer (2014), Bjork & Bjork (2011), and Brown, Roediger & McDaniel's _Make It Stick_ (2014).
