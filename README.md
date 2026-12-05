# INNERG RESEARCH

The public research library of INNERG INTEL. The inaugural research paper,
IGRP-001, is published as the **author-approved first edition**.

- Library: `index.html`
- Online reader: `publications/igrp-001/index.html`
- Original PDF: `publications/igrp-001/IGRP-001.pdf`
- Official emblem: `assets/innerg-emblem.webp`

## Hosting

GitHub Pages publishes the root of `main`. The custom hostname is
`research.innergintel.study`. In the DNS zone for `innergintel.study`, set
a `CNAME` record with host `research` and target `innergclaw.github.io`.
Enable **Enforce HTTPS** in repository Settings → Pages once GitHub has
issued the custom-domain certificate. Hosting is GitHub Pages only.

## Editorial links

Link visible mentions of the author, Nasirr Mayo, to [NAS ~ Hub](https://nasirr.innergintel.study). Keep the original approved PDF unchanged unless updating that edition separately.

## Layout

The library and the IGRP-001 reader share a sticky sidebar (960px and up) that becomes a drawer behind a Menu button on smaller screens. Behavior lives in `assets/nav.js`. The footer uses the existing INNERG Pulse sign-up page and the INNERG Newsletter Substack embed. The display face is a Latin subset of Fraunces (SIL OFL) in `assets/fonts/`.
