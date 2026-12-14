# Community Sampling: prototypes

Live pages: https://juliabenable.github.io/phyla-community-sampling-1/

| Page | File |
|---|---|
| Start here | `index.html` |
| Brand Portal side | `brand.html` |
| Member flow in the app | `creator.html` |

Static, self-contained HTML prototypes with sample data (no framework). Styles and images are inlined, so the files are large.

- The brand side mirrors the shipped Buy, Try, Share pages of the Brand Portal.
- The member side reuses the app styles of the Buy, Try, Share flow.

Deep links:

- `brand.html?stage=ready|invoiced|pickday|filling|saleday|trying|reviews|done&view=camp` (on sale day, add `&live=1` for the moment after the coupon is confirmed)
- `creator.html?moment=pre|sale|wait|try|review|fb|in|paid|missed|none`
- `creator.html?list=a|b|c` opens the offers page in one of its three designs (it can be combined with `moment`)
