# Tiancheng Zhang

**Head of Engineering at Galasail Labs** · Data platforms and machine learning systems

I lead engineering for the data platform that takes datasets from collection through processing, annotation and delivery to customers. I built our data governance and marketing platforms from scratch and designed our AWS workflows for data storage and annotation.

[Portfolio](https://tczhang-hash.github.io/) · [LinkedIn](https://www.linkedin.com/in/tiancheng-zhang-8b0004290/) · Shenzhen, UTC+8 · English and Mandarin

## Can a completed export still be missing a record?

Yes. With SQLite autocommit enabled, a failed insert left a four-record export marked complete with only three records on disk. The next run made **zero requests**. I fixed it by committing each page and its cursor in one transaction. The regression tests inject a failure before each insert across four page sizes and two transaction modes.

[Try the failure simulator](https://tczhang-hash.github.io/checkpoint.html) · [Inspect the fix](https://github.com/tczhang-hash/resumable-graphql-export/blob/main/export_products.py) · [Run the tests](https://github.com/tczhang-hash/resumable-graphql-export#reproduce-the-failure)

## What gets lost when search rankings are combined?

In a benchmark I built, dense search found a Spanish answer to an English question about drinking water. Reciprocal rank fusion dropped it from the top three. Across 18 synthetic queries in six languages, fusion reduced nDCG@3 on 17 queries and tied on one. This small fixture lets you trace the failure to individual documents.

[![Mean nDCG at three. BM25 0.440, dense retrieval 0.952, rank fusion 0.534.](./comparison.svg)](https://tczhang-hash.github.io/#retrieval)

[Inspect the rankings](https://tczhang-hash.github.io/#retrieval) · [Reproduce the CPU benchmark](https://github.com/tczhang-hash/multilingual-channel-retrieval)

## More work

- [GPU rendering in Blender](https://github.com/Radioactive-piece/SupremeBlendLuxCore/pull/4) · Submitted a viewport patch and checked a 31-pixel shift in a headless NVIDIA L4 benchmark using object IDs.
- [The 311 clock](https://tczhang-hash.github.io/311.html) · Change the cutoff for 4,321 San Francisco service requests and see how many remain open.
- [Power below zero](https://tczhang-hash.github.io/prices.html) · Compare 2,160 wholesale electricity price observations in South Australia across two daily windows.

M.A. in Statistics, Columbia University · B.S. in Honors Applied Mathematics, The Ohio State University
