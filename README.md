# RigRoute

**Your setup, figured out.** RigRoute is a gaming and creator setup command centre: track your equipment, plan a workspace, map upgrades and work through practical optimisation checks.

## Current MVP

- Responsive dashboard for desktop and mobile
- Equipment inventory with categories, intended use, optional prices, user-entered specs/notes, searchable text and category filters, plus optional default connector/port-role details
- Setup coverage overview and tracked equipment value
- Saved setup brief with a target budget and priorities
- Upgrade route with estimated costs and priority levels
- Basic connection checker for connector names and port direction, with saved checks and inventory-linked defaults
- Interactive 8 × 6 conceptual room planner with add, select, move, rotate and remove controls
- Practical gaming, audio, recording and workspace tune-up checklist
- Browser-local persistence using localStorage

## Run locally

Open `index.html` in a modern browser. No build step or dependencies are required.

## Data and privacy

The current MVP stores its data in the browser's localStorage on the device being used. It does not currently have accounts, cloud sync, a verified product catalogue, device-specific compatibility data or payments. The connection checker only compares selected or user-entered connector types and port roles; inventory connector details are optional user-entered defaults, not verified specifications; it does not verify bandwidth, supported features, power delivery, adapters or device-specific compatibility. Do not treat estimated prices or checklist items as verified product recommendations.

## Roadmap

1. Validate the core workflow with real gamers and creators.
2. Add structured equipment specifications and evidence-based compatibility checks.
3. Build richer workspace planning and upgrade comparisons.
4. Add optional account-based sync only when there is a clear user need.
5. Test monetisation only after the product delivers repeat value.

RigRoute is an independent project. Product names and trademarks belong to their respective owners.


## Equipment comparison

The My setup page includes a side-by-side comparison for two saved inventory items. It recognises clearly labelled values in user-entered notes (for example, `CPU: Ryzen 5 5600`, `GPU: RTX 5060`, `RAM: 16GB`, `Storage: 1TB SSD`, or `Refresh rate: 144Hz`). Missing or unlabelled values remain unknown. Matching text is not proof of equivalent performance or device compatibility; this is a comparison of the user's notes, not a verified product-specification database. The parser also recognises common shorthand entries such as `Ryzen 5 5600 · RTX 5060 8GB · 16GB RAM · 1TB SSD`, while leaving unsupported or ambiguous values unknown.

## Sourced starter gear catalogue

The Gear catalogue page currently contains four starter entries: AMD Ryzen 5 5600, NVIDIA GeForce RTX 5060 reference specifications, Kingston FURY Beast DDR4 series, and Kingston NV3 1TB (SNV3S/1000G). Each entry links to a manufacturer page or datasheet and can be added to the local equipment inventory. The catalogue is intentionally small; it does not imply that these products are suitable for every build or compatible with one another. Exact model variants and part numbers must be checked against the linked manufacturer source. Prices are not included.

## Catalogue expansion

The searchable Gear catalogue includes six entries, each with a manufacturer source link and a source-check date in the interface:

- AMD Ryzen 5 5600 — AMD
- NVIDIA GeForce RTX 5060 reference specifications — NVIDIA
- Kingston FURY Beast DDR4 series — Kingston
- Kingston NV3 1TB (SNV3S/1000G) — Kingston
- Dell 27 Gaming Monitor G2724D — [Dell UK product page](https://www.dell.com/en-gb/shop/accessories/apd/210-BHTK)
- Logitech C920 HD Pro Webcam — [Logitech UK product page](https://www.logitech.com/en-gb/shop/p/c920-pro-hd-webcam.960-001055)

The Dell entry records its QHD resolution and different maximum refresh rates over DisplayPort and HDMI. The Logitech entry records 1080p/30fps, its 78° diagonal field of view, autofocus and built-in stereo microphones. Catalogue specifications were checked against the linked manufacturer pages on 29 December 2026. The list remains a starter catalogue, not an exhaustive database; confirm exact variants and supported features with the manufacturer before making a purchase or compatibility decision.

## Catalogue and equipment comparison

The Compare equipment panel now lets users choose from either their saved inventory or the six-product sourced starter catalogue. It compares available labelled fields side by side and links catalogue entries back to their manufacturer sources. Missing fields are shown as not listed; they are not treated as proof that a product lacks a feature. The comparison is a specification-text reference only and does not score products, benchmark performance, establish compatibility or recommend a purchase. User-inventory values remain user-entered.

## Additional peripherals in the catalogue

The starter catalogue also includes the Logitech G502 X wired gaming mouse and Elgato Wave:3 MK.2 USB microphone. Their manufacturer source links and check dates are shown in the app. The comparison parser recognises additional peripheral and microphone fields such as weight, sensor, switch type, capsule, polar pattern, bit depth, sample rate, frequency response and connection. This remains a comparison of listed specifications, not a quality score or compatibility guarantee.

## Inventory-linked build route

The Build & plan page can generate a checklist based on the saved setup type, priority, target budget and inventory categories. It shows which core areas are already represented and which may be worth reviewing. Missing categories are prompts, not automatic purchase recommendations; the target budget is displayed separately and is not reduced by the estimated value of existing equipment. The route is generated locally from the user's saved data.

## Catalogue-to-upgrade workflow

Each catalogue card can add a product either to the equipment inventory or to the upgrade route. Catalogue-derived upgrade ideas retain the manufacturer source link and product category, start at Medium priority, and deliberately leave cost unset until the user checks a retailer. Duplicate catalogue upgrade entries are prevented. The route total counts only entered estimates; unknown prices are labelled rather than treated as free.

## Upgrade route editing

Upgrade entries can be edited after creation. Users can set or clear an estimated GBP cost, change priority, update the reason/notes, and track status as Considering, Planned, Purchased or Skipped. Catalogue-derived entries retain their manufacturer source link. Unknown prices remain unset and are excluded from known-estimate totals rather than being treated as free.

## Budget-aware upgrade planning

The Upgrade Route includes a budget planner linked to the target budget in Build & plan. Users can also set the target directly on the Upgrade Route page. It separates known planned estimates (Considering and Planned) from Purchased items, excludes Skipped items, flags missing prices, shows remaining budget or the amount over target, and lists active ideas in priority order. This uses user-entered estimates only; it does not fetch live retailer prices or decide what someone should buy.

## Retailer price research on upgrades

Each upgrade can store a retailer name, a manually checked price, a product-page URL and the date the price was checked. The retailer price takes precedence over the rough estimate in budget totals; clearing it falls back to the estimate. Product-page links are limited to HTTP(S) URLs. This is user-entered research, not an automatic price feed, stock check, endorsement or guarantee that a price remains current. Recheck the retailer before purchasing.

## Expanded creator gear catalogue

The curated starter catalogue now includes Logitech Brio 500, HyperX SoloCast 2 and Elgato Stream Deck Neo, in addition to the existing PC, display, camera, mouse and microphone entries. Each new entry links to manufacturer information and records the date the specifications were checked. The comparison view now recognises additional creator-relevant fields including camera megapixels, focus type, microphone type, custom keys, additional controls and dimensions. Catalogue specifications are not a substitute for checking the exact product revision, operating-system requirements, ports and included accessories before purchase.

## Catalogue browsing and comparison

The gear catalogue supports text search, category filtering and sorting by featured order, product name or category. Equipment comparisons render as a side-by-side specification table and omit fields that are not listed for either item. When a field appears for only one product, the other is explicitly shown as not listed. The comparison remains a reference of supplied specification text, not a benchmark, product ranking or compatibility verdict.

## Expanded peripherals and capture catalogue

The starter catalogue now also includes the wired Logitech G515 TKL, Razer DeathAdder V3, Elgato HD60 X and ASUS TUF Gaming VG27AQ3A. Keyboard and capture-card categories are available in the catalogue filter. Comparison fields include additional keyboard, display and capture-card details, including capture versus passthrough limits. The HD60 X entry distinguishes capture limits from passthrough limits; the ASUS monitor entry distinguishes DisplayPort and HDMI refresh-rate limits. Always verify the exact regional model and connection path on the linked manufacturer page. These entries are specification references, not compatibility checks or performance rankings.

## Evidence-aware connection checks

The Connections checker now has a small exact-model port profile for selected catalogue products: Dell G2724D, ASUS VG27AQ3A, Elgato HD60 X (including its analogue audio input), Elgato Wave:3 MK.2, Elgato Stream Deck Neo, Logitech Brio 500 and HyperX SoloCast 2. Where manufacturer specifications clearly identify a port and its role, the checker can warn when a selected connector or direction conflicts with that profile and links back to the manufacturer source. Products without a recorded profile continue to use the user's selected connector and role, explicitly treated as unverified. Different connector types are classified as needing further investigation rather than automatically impossible, since a specific adapter or alternate route may exist. A positive result still does not verify bandwidth, resolution, refresh rate, power delivery, cable capability, adapter support or end-to-end compatibility.

## PC component compatibility checker

The My setup page includes a first compatibility checker for CPU-to-motherboard and memory-generation pairings. It reads explicit fields from equipment notes, including `Socket: AM4`, `Chipset: B550`, `Memory type: DDR4` and `CPU support: Ryzen 5000`. The AMD Ryzen 5 5600 catalogue profile records its AM4 socket, DDR4 memory type and AMD-listed supported chipset families (X570, X470, X370, B550, B450, B350 and A520). A listed chipset result is deliberately qualified: users must still check the exact motherboard model, PCB revision and minimum BIOS version. The Kingston FURY Beast DDR4 series profile identifies DDR4 only; it does not claim every kit speed or capacity is supported by every board. Mismatched recorded sockets or memory generations are flagged, while missing details remain unknown. This is a first-pass checker, not a complete PC build validator or memory QVL checker.

Sources used for the Ryzen 5 5600 profile: [AMD Ryzen 5 5600 specifications](https://www.amd.com/en/support/downloads/drivers.html/processors/ryzen/ryzen-5000-series/amd-ryzen-5-5600.html) and [AMD AM4 chipset compatibility table](https://www.amd.com/en/products/processors/chipsets/am4.html).

## Exact motherboard CPU support and BIOS evidence

The PC compatibility checker now includes the ASUS TUF GAMING B550-PLUS as a model-specific motherboard catalogue entry. Its structured profile records AM4, B550, DDR4, four DIMM slots, up to 128GB, and DDR4-3200 standard memory support (with higher listed speeds requiring overclocking). ASUS's exact CPU support list records the Ryzen 5 5600 as validated on all listed PCB revisions from BIOS 2423. When this exact CPU/motherboard pair is checked, RigRoute reports the minimum BIOS version and links directly to ASUS's CPU support list. If a BIOS version is entered in the motherboard notes and is numerically below 2423, RigRoute warns that it is below the listed minimum. If the selected CPU is not in the board's recorded exact-model support list, RigRoute does not infer support from the chipset alone. A clearly mismatched socket is reported first. Memory generation matching remains a preliminary check; speed, capacity, kit part number and ASUS memory QVL still need separate verification.

Sources: [ASUS TUF GAMING B550-PLUS specifications](https://www.asus.com/uk/motherboards-components/motherboards/tuf-gaming/tuf-gaming-b550-plus/techspec/) and [ASUS TUF GAMING B550-PLUS CPU support list](https://www.asus.com/uk/motherboards-components/motherboards/tuf-gaming/tuf-gaming-b550-plus/helpdesk_cpu/?model2Name=TUF-GAMING-B550-PLUS).

## Expanded motherboard and exact RAM checks

The gear catalogue includes the MSI B550-A PRO with manufacturer-listed AM4, B550, DDR4, four DIMM slots and up to 128GB. MSI lists Ryzen 5000 desktop processor support for the board family; RigRoute deliberately reports this as series-level evidence and does not invent an exact Ryzen 5 5600 minimum BIOS version. Users should follow MSI's CPU compatibility page for the exact CPU and BIOS.

The ASUS TUF GAMING B550-PLUS profile now records a captured qualified-memory list entry for Kingston FURY Beast part number **KF432C16BB/16**. The catalogue includes that specific 16GB DDR4-3200 CL16 module. When a board profile has QVL entries, RigRoute asks for the exact RAM part number and distinguishes a listed part from a part number not found in the stored entries. Not found is explicitly not treated as proof of incompatibility. Other motherboard profiles without stored QVL data receive only a memory-generation check. Speed, capacity, DIMM population, BIOS and CPU-dependent memory behaviour still require checking against the current manufacturer documentation.

Sources: [MSI B550-A PRO specifications](https://www.msi.com/Motherboard/B550-A-PRO/Specification), [MSI B550-A PRO support](https://www.msi.com/Motherboard/B550-A-PRO/support#cpu), [ASUS TUF GAMING B550-PLUS memory QVL](https://www.asus.com/us/motherboards-components/motherboards/tuf-gaming/tuf-gaming-b550-plus/helpdesk_qvl_memory?model2Name=TUF-GAMING-B550-PLUS), and [Kingston's ASUS TUF GAMING B550-PLUS memory compatibility listing](https://www.kingston.com/en/memory/search/model/101288/asus-tuf-gaming-b550-plus-motherboard).

## Test RigRoute in a browser

RigRoute is a static, single-file app. To publish a browser-accessible test version with GitHub Pages:

1. Open this repository's **Settings → Pages**.
2. Under **Build and deployment**, set **Source** to **GitHub Actions**.
3. The workflow `.github/workflows/deploy-pages.yml` deploys the root `index.html` whenever a commit reaches `main`, and can also be run manually from the Actions tab.
4. After the first successful deployment, open **https://popcornparty.github.io/rigroute/**. The first deployment can take a few minutes.

The app stores its setup data in the current browser's local storage, so data does not automatically sync between devices or browsers. This is a test deployment, not a production service.
