# RAG in Production — AI Engineering Journal

A responsive, editorial-style technical guide to designing, evaluating and operating **production RAG (Retrieval-Augmented Generation)** systems. Pure HTML, CSS and JavaScript. No build step, no dependencies.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

## Contents of the guide

| # | Section | Topics |
|---|---------|--------|
| 00 | Thesis | RAG is a system, not a chatbot |
| 01 | System architecture | Write path vs read path, versioned corpus, atomic publish, access control at retrieval |
| 02 | Retrieval design | Dense, sparse (BM25) and hybrid search, Reciprocal Rank Fusion |
| 03 | Data preparation | Semantic chunking, metadata, provenance |
| 04 | Quality engineering | Recall@K, Precision@K, MRR/NDCG, faithfulness, abstention |
| 05 | Reliability & performance | P50/P95/P99 latency, tracing, caching, load testing |
| 06 | Build plan | 4-phase roadmap and architecture decisions |
| 07 | Takeaway | Summary principles |

## Features

- Reading-progress bar that fills as you scroll
- Responsive layout with a mobile navigation menu
- One-click "Copy formula" button for the RRF formula
- Architecture diagrams built purely with HTML/CSS
- Light and dark sections for visual rhythm

## Tech stack

- **HTML5**: semantic article structure
- **CSS3**: custom responsive design (flexbox and grid)
- **Vanilla JavaScript**: scroll progress, menu toggle, clipboard copy
- **Google Fonts**: DM Sans, DM Mono, Space Grotesk

## Project structure

```
rag_production_studio/
├── index.html    # Page structure and content
├── styles.css    # Responsive editorial design
├── app.js        # Reading progress, mobile nav, copy button
└── README.md
```

## Run locally

```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
```

Then open `index.html` in any modern browser.

Optional local server:

```bash
python -m http.server 8000
# open http://localhost:8000
```

## Deploy on GitHub Pages

1. Push the files to the root of your repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select the `main` branch and the `/ (root)` folder, then **Save**.
5. Your site will be live at `https://<your-username>.github.io/<your-repo>/`.

## Customize

- **Author name and branding**: edit the topbar, hero and footer in `index.html`.
- **Colors and fonts**: edit the styles in `styles.css`.
- **Content**: edit the sections in `index.html`.

## Notes

- The latency values (P50 180 ms, P95 900 ms, P99 2.0 s) are **illustrative examples, not benchmark claims**. Replace them with measured results before using this as a real case study.
- Fonts load from Google Fonts, so an internet connection is needed to see them as designed.

## License

Add a license of your choice, for example [MIT](https://choosealicense.com/licenses/mit/).
