# Pictures print as empty boxes (lazy loading)

**What Susan was doing:** printing the SISTERS chapters one page at a time. Some pictures print as an empty box (the `ds` shadow/frame at the right size, no picture).

**Cause (likely, see "Not tested"):** `incs/easy-img.php:148` puts `loading='lazy'` on every image made with the image shortcut. If Susan prints without scrolling through the page first, the pictures further down haven't been fetched.

**What I checked** on `sisters-chapter-1.html` (8 lazy images, 2 plain `<img>` without `loading`):

- In the Claude app's browser pane (Chromium 156), 3 seconds after loading with no scrolling: 1 of 8 lazy images loaded; both plain ones loaded.
- Jumping straight to the bottom: only 2 of 8 loaded (the first and last). Scrolling down gradually: all 8.
- Headless Chrome `--print-to-pdf` with no scrolling: all 10 pictures are in the PDF, so Chrome fetches lazy images when printing.
- All the image files exist in `html/imgs/`.

**Not tested:** Safari printing, or which browser Susan prints from. Safari is my guess, since Chrome's own printing worked.

**Workaround given to Susan:** scroll slowly to the bottom before printing, or print from Chrome.

**Possible fixes:**

1. Drop `loading='lazy'` from `easy-img.php`. Simplest; most pages have only a handful of pictures.
2. Keep it, and in `incs/lazyload-imgs.js` switch all `img[loading=lazy]` to `eager` shortly after the page's `load` event. Doing it only on `beforeprint` may be too late for the pictures to arrive.

The bio photo in the footer (`guts/template-post.php:67`, `data-src` + `lazyimg`) depends on scrolling too, through `lazyload-imgs.js`.

**Other print problems seen while making PDFs of the SISTERS pages** (I fixed these only in the temporary copies used for the PDFs; nothing on the site was changed):

- `sisters-family-chart.html`: the chart's `min-width:720px` inside an `overflow-x:auto` box cuts off its right edge on Letter paper (Andrew Jackson and Effie). A print rule setting `min-width:0; width:100%` fixes it.
- Captions can land on the page after their picture. `@media print { .img_container { break-inside: avoid } }` fixes it.
- `img.ds` shadows print as heavy dark bars, sometimes alone at the bottom of a page. `box-shadow: none` in print fixes it.

All could go in a small `@media print` block in the shared or site stylesheet.
