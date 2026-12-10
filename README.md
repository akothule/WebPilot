# WebPilot

A cloud-based web search engine built as the final team project for CIS 5550 at the University of Pennsylvania. We designed it as an end-to-end pipeline: a distributed crawler gathers pages from the open web (honoring robots.txt and per-site rate limits), batch jobs write crawl content into a shared key-value store, and further jobs build an inverted index plus PageRank authority scores on top of that corpus. A ranking service combines TF-IDF with PageRank to answer queries, and a browser frontend talks to that API to serve results—highlighted snippets, infinite scrolling, empty states, and an **I'm Feeling Lucky** jump to the top hit.

The system was built in Java on a custom distributed stack used in the course (Flame workers for parallel jobs and a partitioned KVS for storage). We split the work across crawl/index/PageRank jobs, the search/ranking server, and the UI, then wired them into one runnable pipeline so a query path goes from indexed documents all the way to the browser.

## Team

### [Yuzi Li](https://github.com/codebyyuzi): Web crawling & data collection

- Built the distributed crawler that fetches pages from the open web
- Wrote a clean crawl corpus into KVS for downstream jobs
- Handled URL normalization, deduplication, robots.txt, and per-site rate limiting
- Filtered low-quality and non-English pages
- Stored each page with URL, HTML, title, HTTP status, and related metadata

### [Joseph Ismael](https://github.com/JoeyIsmael): Indexing & PageRank

- Processed the crawl corpus into a searchable inverted index
- Mapped terms to documents with frequency signals for ranking
- Computed corpus statistics needed for TF-IDF
- Ran PageRank to produce authority scores per document
- Delivered the index and ranking inputs used by the query service

### [Zhe Wang](https://github.com/zwang752): Query processing & search ranking

- Normalized and tokenized user queries
- Retrieved candidate documents from the inverted index
- Scored results with TF-IDF combined with PageRank
- Exposed a search API that returns ordered top results
- Provided titles and snippets for the frontend to display

### [Ayush Kothule](https://github.com/akothule): Frontend & user interface

- Built the browser UI for search input and results display
- Integrated with the ranking service over HTTP
- Used a mockable result contract (URL, title, snippet, score) for parallel development
- Implemented infinite scrolling, highlighted matches, and empty states
- Added **I'm Feeling Lucky** to jump straight to the top result

## Demo

[Watch the demo video](docs/webpilot-demo.mp4)

https://github.com/user-attachments/assets/7546af1d-92fc-4d5d-b957-35f4af5fc75a

## Features

### I'm Feeling Lucky

From the home page, **I'm Feeling Lucky** skips the results list and opens the top-ranked page for your query.

![Home page with WebPilot Search and I'm Feeling Lucky buttons](docs/screenshots/im-feeling-lucky.png)

### Infinite scrolling

More results load as you scroll. A **Loading more results...** indicator appears while the next page is fetched.

![Search results for "university" with infinite scroll loading more](docs/screenshots/infinite-scrolling.png)

### Bolded matched words

Result snippets highlight the query terms in bold so you can see why each page matched.

![Search results for "turkey recipe" with matched words in bold](docs/screenshots/bolded-matched-words.png)

### Empty query prompt

Submitting search with an empty box shows a prompt to fill in the field before running a query.

![Home page prompting the user to fill out the search field](docs/screenshots/empty-query-prompt.png)

### No results found

When nothing matches, the UI shows a clear empty state with tips for refining the query.

![No results page for an unmatched query](docs/screenshots/no-results.png)

## Source code

This was a school project, so the source code is not included in this repository.
