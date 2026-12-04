# Hinge Reviews: Search, Browse, and Classification

This project explores how users describe their experiences with Hinge through a collection of 493 App Store reviews posted between September 16 and October 4, 2026. Using a custom classification system, machine learning, and information retrieval methods, I developed an interactive browser that allows users to explore reviews by topic and sentiment.

**Live browser:** https://rubyasanchez.github.io/info202-hinge-finalbrowser/

**Report:** [report.pdf](report.pdf)

## How to use the browser

Open the live browser using the link above or download the repository and open `index.html` in your browser. You can search for keywords, filter reviews by topic, platform evaluation, and star rating, and combine search with browsing. You can also distinguish between reviews that I labeled by hand and those labeled by the trained classifier.

## What's in this repo

- `index.html`: Interactive search and browse interface for exploring the review collection.
- `codebook/`: Classification scheme, including facet definitions and coding guidelines.
- `data/`: Hinge App Store review collection, including 200 hand-labeled reviews and 293 classifier-labeled reviews.
- `notebooks/`: Four Jupyter notebooks documenting the methods used throughout the project:
  - **Classification:** Trains and evaluates a classifier using the hand-labeled reviews.
  - **Ranked retrieval:** Implements BM25 keyword search and evaluates retrieval performance.
  - **Search vs. browse:** Compares the effectiveness of searching and browsing for different information needs.
  - **Retrieval-Augmented Generation (RAG):** Explores how retrieval affects the accuracy and reliability of generated answers.
- `retrieval/`: Information needs and relevance judgments used to evaluate retrieval performance.
- `report.pdf`: Final project report documenting my methodology, findings, and reflections.

## My facets

I developed two facets to capture different aspects of each review:

- **Primary Topic:** Captures what the review is primarily about, such as dating outcomes, pricing, or technical issues.
- **Platform Evaluation:** Captures how the reviewer evaluates their experience with Hinge, categorized as positive, negative, or mixed.

Each review receives one label per facet. The original App Store star rating is also included as an additional browsing facet.

## Running the notebooks

Open the notebooks in Google Colab and upload the required data files as indicated in each notebook. The RAG notebook requires a GPU runtime.

## AI use

I used Claude to assist with writing and debugging the code for my notebooks and building the interactive browser. I developed the classification scheme, hand-labeled 200 reviews, created information needs and relevance judgments, and evaluated the results. All interpretations, reflections, and conclusions are my own.

---

This project was completed for INFO 202 at the University of California, Berkeley. It is not affiliated with or endorsed by Hinge.
