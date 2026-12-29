# Atlas

Atlas is a visual, interactive encyclopedia focused on **PC hardware, gaming, consumer technology, engineering and modern history**.

It combines live reference articles with Atlas-built learning tools, topic hubs and original explainers.

## Explore Atlas

- **Focused topic guide:** five main areas with specialist subcategories.
- **Live encyclopedia search:** Wikipedia search with autocomplete and article thumbnails.
- **Detailed reference articles:** article sections, images, tables, contents navigation, related topics and links to original sources.
- **Interactive explainers:** selectable CPU, GPU, RAM and SSD component diagrams.
- **Comparisons:** side-by-side topic summaries, with preset comparisons and custom topic pairs.
- **Visual timelines:** selected milestones in computing, gaming and modern history.
- **Topic hubs:** dedicated browsing pages for each main subject.
- **Facts and featured topics:** image-led entry points into important subjects.
- **Atlas Originals:** independently written educational guides that explain technical ideas step by step.
- **Curated collections:** connected reading paths such as Build a PC, Inside a Gaming PC and The History of Gaming.
- **Personal library:** save articles and revisit recently opened pages on the same device.
- **Mobile-friendly PWA:** responsive layout, installable app metadata and a cached static app shell.

## Content and attribution

Reference articles and article images are retrieved live from Wikipedia and Wikimedia APIs. Atlas does not claim ownership of that material. Article pages link to their original Wikipedia pages; image attribution and licence information remain available from the relevant Wikimedia source pages. Wikipedia text is available under CC BY-SA; individual media files can have different licences.

Atlas Originals are educational overviews written for this project. They are not substitutes for detailed source articles; they link readers to reference topics for further reading.

Comparison pages provide short topic summaries, not live hardware benchmarks or buying recommendations. Always check the exact model and current manufacturer specifications when comparing products.

## Personal data

Saved articles and recently viewed topics are stored in the browser's local storage on the device. They are not synced between devices or accounts.

## Technology and deployment

- Static HTML, CSS and JavaScript.
- Wikipedia MediaWiki Action API and REST summary API.
- GitHub Pages deployment.
- Service worker caches the static application shell; live article content requires an internet connection.

The repository name remains `rigroute` for continuity, while the application is branded **Atlas**. The previous 3D catalogue and viewer have been retired.
