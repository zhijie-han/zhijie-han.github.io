# Academic website maintenance

## Current release
The first public release uses checked-in static HTML in docs/ generated from the staged Quarto page sources using a lightweight HTML renderer, because the current deployment environment does not have Quarto installed. This is not a Quarto render. The approved PDF is copied as the same Git blob to docs/Zhijie_CV.pdf and docs/CV.pdf (legacy URL). Original portrait and publication records are retained.

GitHub Pages source: main /docs (confirmed by the repository owner). Default project URL: https://zhijie-han.github.io/

## Future updates
The QMD files and CV.md are the editable sources. Add one dated QMD record per new activity in activities/. To return to the normal Quarto workflow, install Quarto, run quarto render from the repository root, verify all generated docs/ pages, the portrait, PDF, links and mobile layout, then commit the sources and docs/ together. Verify the actual Pages deployment after merging. Do not treat the static initial release as proof of a successful Quarto build.

Keep the public CV and website consistent with the approved CV master. Update publication and presentation status only after checking the evidence. The three original WeChat announcements are listed together until their exact correspondence to the activities is confirmed. No attendance numbers have been added. Keep private drafts and supporting evidence outside the public repository.

## Search visibility (2026-12-05)
Keep the canonical homepage as https://zhijie-han.github.io/ (not index.html). The static HTML uses page-specific titles, descriptions, canonical URLs, Open Graph and X metadata, and the homepage ProfilePage/Person JSON-LD. The homepage QMD includes the profile schema and aliases. After a future Quarto render, restore/check the same canonical URLs, homepage links, sitemap and social metadata before publishing; do not add a second canonical tag. Preserve the Search Console verification file in the root and docs/ and its resource entry in _quarto.yml. Only add identity links that the owner confirms. Do not claim Google indexing or rankings without checking Search Console.

## Favicon
The ZH monogram uses #172D43 and white. Keep images/favicon.svg and images/favicon-96.png in the source and docs/images/; all public HTML pages reference both, and Quarto uses the 96px PNG. Preserve the portrait and original site-logo.png asset. The root-domain user site can have its own search favicon; actual display is Google's decision.

## Root-site migration
Canonical repository: zhijie-han/zhijie-han.github.io. Canonical URL: https://zhijie-han.github.io/. Preserve the original project repository and its history. The previous GitHub username is no longer controlled; legacy-host redirects cannot be guaranteed. Current static release is not a Quarto render. Use main /docs as Pages source; verify each subsequent render and SEO configuration before deploying.

## Research positioning (2026-12-06)
The owner approved a problem-led introduction in comparative politics, political economy of development and Chinese politics, with subnational governance in China as the empirical focus. Research is ordered Political Economy of Development, Digital Governance, Chinese Communist Party: History and Organisation, then Research Approach. Keep institutional/qualitative and quantitative/computational approaches together, without adding unconfirmed fieldwork, interviews or archival research. Preserve the existing identity aliases and current degree information; keep QMD, published HTML, search index and profile metadata aligned.
