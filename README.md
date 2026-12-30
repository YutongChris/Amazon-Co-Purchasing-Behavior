# Amazon Co-Purchasing Behavior

**Question.** When customers buy a product on Amazon, do the products they also buy come from the
same category, or from different ones?

This Rust project parses Amazon product metadata, builds directed co-purchase graphs from a random
sample of 100,000 products, and measures how strongly each category connects to itself and to others.

## Key findings

1. **Books, music and DVDs are bought within their own category.** 99% of co-purchase links from books
   lead to other books; the share is 98% for music and 94% for DVDs.
2. **Video is the exception.** 62% of co-purchase links from videos lead to a different category.
3. **Books have the densest network.** Within its own category, a book links to 0.43 other sampled
   products on average, compared with 0.36 for music and 0.15 for video.

## Data

[Amazon product co-purchasing network metadata](https://snap.stanford.edu/data/amazon-meta.html) from
Stanford SNAP, collected in summer 2006: 548,552 products (books, music CDs, DVDs and videos) and
7,781,990 reviews. The file is too large for GitHub, so it has to be downloaded separately.

The analysis relies mainly on these fields:

| Field                  | Used for                                              |
| ---------------------- | ----------------------------------------------------- |
| `ASIN`               | Matching products to each other                       |
| `group`              | Product category                                      |
| `similar`            | Co-purchased products ("people who buy X also buy Y") |
| `salesrank`, reviews | Category summary statistics                           |

## Method

```
amazon-meta.txt
  -> parse products and reviews
  -> clean: fill in missing titles and sales ranks
  -> draw a random sample of 100,000 products
  -> category graphs (3 largest categories, links inside the category only) -> average degree
  -> global graph (all sampled products)                                    -> co-purchase ratios
```

Each node is a product. An edge X -> Y means that Y is listed in the `similar` field of X.

* **Average degree**: outgoing links per product within a category graph. The code and the write-up call
  this "average degree centrality"; it is not normalised by graph size.
* **In-category ratio**: share of a category's outgoing links that lead to the same category.
* **Cross-category ratio**: share that lead to a different category.

## Results

From one run on 100,000 sampled products. The global graph has 100,000 nodes and 41,427 edges.

**Three largest categories**

| Category | Products | Average sales rank | Average review rating | Average degree |
| -------- | -------: | -----------------: | --------------------: | -------------: |
| Book     |   71,800 |         631,909.61 |                  4.16 |           0.43 |
| Music    |   18,781 |         155,563.89 |                  4.34 |           0.36 |
| Video    |    4,679 |          31,418.92 |                  4.12 |           0.15 |

**Where co-purchase links lead**

| Category | In-category ratio | Cross-category ratio |
| -------- | ----------------: | -------------------: |
| Book     |              0.99 |                 0.01 |
| Music    |              0.98 |                 0.02 |
| DVD      |              0.94 |                 0.06 |
| Video    |              0.38 |                 0.62 |

One possible reason for the video result is overlap with other entertainment categories such as DVD.
The program does not report which categories those links lead to, so this has not been tested.

The full discussion is in [Project writeup.pdf](<Project%20writeup.pdf>).

## Files

| File                                     | What it does                                                        |
| ---------------------------------------- | ------------------------------------------------------------------- |
| `final_project/src/main.rs`            | Runs the full analysis and prints the results                       |
| `final_project/src/data_processing.rs` | Parsing, cleaning, sampling, category summaries, graph construction |
| `final_project/src/data_analysis.rs`   | Average degree and co-purchase ratios                               |
| `final_project/src/test.rs`            | Unit tests for adjacency, average degree and co-purchase ratios     |
| `Project writeup.pdf`                  | Project report                                                      |

## How to run

You need [Rust](https://www.rust-lang.org/tools/install).

```bash
git clone https://github.com/YutongChris/Amazon-Co-Purchasing-Behavior.git
cd Amazon-Co-Purchasing-Behavior/final_project
cargo test
```

To run the analysis, download `amazon-meta.txt.gz` from the
[SNAP page](https://snap.stanford.edu/data/amazon-meta.html), move it into `final_project/`, then:

```bash
gunzip amazon-meta.txt.gz
cargo run --release
```

Use `--release`: each co-purchase link is matched by scanning the whole sample, so the run is slow. To try
it faster, lower `sample_size` in `main.rs`.

## Limitations

* The sample is drawn without a fixed random seed, so results change slightly from run to run.
* A link is kept only if both products are in the sample (about 18% of the catalogue), so the average degrees
  are much lower than in the full network. They are useful for comparing categories, not as absolute values.
* Missing sales ranks are replaced with the largest rank plus one, which affects the average sales ranks.
* The data describes Amazon in 2006 and only covers books, music, DVDs and videos in any depth.

## Reference

J. Leskovec, L. Adamic and B. Adamic. *The Dynamics of Viral Marketing.* ACM Transactions on the Web, 1(1), 2007.
