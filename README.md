# Monk’s Gold

Responsive, buildless website. Serve `dist/` with any static host. Preview: `python3 -m http.server 8765 --directory dist`.

Production: https://www.monksgold.com, deployed by Vercel from GitHub `main`. The earlier Sites preview is separate and may be behind production.

## Current offering

The site presents a limited offering of 100 bottles of Tridib Nandy’s signature elixir: 100 mL at 6,666 USDT per bottle. The primary action is an email reservation request to info@monksgold.com. Personal delivery location, timing, availability, costs and reservation terms are agreed directly before payment. No ceremony or travel package is offered, and travel to the Himalayas is not required by the page. An email or wallet transfer does not automatically reserve inventory.

The owner-supplied formulation names CO₂-extracted yarsagumba, ashwagandha, shilajit, Himalayan mountain honey and additional ingredients in Nandy’s recipe. Exact proportions and private usage references are not published. Performance, vitality and consciousness inform the audience and creator story; no established cognitive enhancement, neuro-healing, life extension or dosage is asserted. The owner supplies the biography and monk-collection account. No centuries-old recipe, extraordinary lifespan anecdote or endorsement has been fabricated.

## Assets and implementation

The original logo, favicon, bottle artwork, illustrated sourcing image and specimen still life remain. The owner-supplied portrait and Himalayan landscape are optimized as WebP. The landscape is framed in CSS to show the peaks above the hillside buildings, with responsive framing. See docs/ASSETS.md.

System fonts, compressed WebP, reserved image dimensions, lazy loading, semantic landmarks, keyboard focus, reduced motion, metadata, JSON-LD, robots and sitemap are included. No runtime JavaScript, automated checkout, inquiry database, analytics or advertising cookies. No fabricated ratings or USDT-as-USD structured offer. Lighthouse numerical scores have not been measured.

The QR at `dist/assets/usdt-erc20-qr.png` encodes `0x1238221EfD236911523aE0E1b78D0B46E9716c1A` and was decoded and verified before its original publication. It encodes the address only, not an asset, network or amount. USDT payments on Ethereum (ERC-20) are arranged and confirmed directly by the owner.

See docs/COMPLIANCE.md for internal content review and outstanding product requirements. These documents are outside the deployed `dist/` directory. Email links are checked without sending test messages; mailbox ownership and delivery are not verified.

Editorial order: product and reservation offer, monk sourcing, formulation, creator, delivery. The hero uses “Nature’s Superintelligence” as the brand headline. The quality section separates CO₂ extraction from blending the ingredients. Creator references are confined to the portrait/biography section, and allocation language has been replaced with reservation language.

The product section now introduces personal use for founders, AI researchers and executives. The hero uses a single color, size and upright type style. Daily dose, a one-year supply claim and cognitive-effect claims await confirmed finished-product directions, storage/shelf-life information and relevant human evidence; they are not published.


## Four-page edition

- `/`: current offering, personal-use positioning, background previews and reservation/payment flow.
- `/origins/`: Himalayan sourcing, community relationships and whole specimens.
- `/extraction/`: CO₂ extraction, the preparation/blending distinction, named ingredients and quality questions.
- `/about/`: Tridib Nandy, Dr. Ashley Amas and Manoj Kumar, with supplied/extracted portraits.

Shared header/footer navigation is visible on mobile. Every page has a canonical URL, unique title/description, Open Graph data and structured data; subpages have breadcrumbs and the team page includes Person entities. The sitemap lists all four public pages. Static directory routes require no framework or runtime JavaScript. Legacy homepage section anchors remain on the new background preview cards.

The reference PDFs supplied editorial inspiration and team material. They are not included in the deployed site or repository. The earlier proposed product range, investment information, tier prices and annual release quantities are not adopted. The current 100-bottle/100 mL/6,666 USDT offering remains authoritative.

The fifth page, `/effects/`, covers performance and vitality goals, ingredient research and illustrative audience routines. It is linked from the shared navigation and homepage.
