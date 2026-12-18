# Can AI help reviewers document the movement of Ukrainian children?

**Independent research in progress · December 2026**  
Appendix audit and source access check complete. Reviewer comparison pending. I have no affiliation with Yale.

Yale School of Public Health’s Humanitarian Research Lab documented the movement of children from Ukraine to Russia and occupied Crimea in [*Counting the Taken*](https://ysph.yale.edu/hrl/news-article/counting-the-taken-38601-of-ukraines-children-moved-to-russia-and-occupied-crimea/). I wanted to know whether AI could help a reviewer reconstruct those movements from the cited evidence faster while preserving accuracy.

## Why matching the total can hide a mistake

With AI assistance, I checked the structure of Appendix III and summed its 132 location totals. They add up to Yale’s published figure of 38,601. That checks the arithmetic. The workbook lists 1,144 citations by location, but it doesn’t say which reports describe the same group of children. I can’t use it alone to verify individual movements or independently establish a count of children.

Consider a **fictional example**. Two groups of 40 arrive at the same destination on different days. Two articles cover the first arrival. One covers the second.

| What the reviewer records | Location total | Distinct arrivals correctly identified |
|---|---:|---:|
| Both arrivals, each counted once | 80 | 2 of 2 |
| The first arrival twice, the second missed | 80 | 1 of 2 |

Both answers pass a spreadsheet check. Only the first accounts for both groups. I chose to score each movement against independently reviewed evidence and use location totals as a secondary check after reviewers submit their answers.

## What the access check changed

Some locations shared citations. I grouped locations that shared an original or archive link into a single packet so the same link couldn’t appear in both development and testing. The pilot has two development packets and six reserved for testing.

On December 17, the AI-assisted access check covered 44 distinct original URLs and 41 archive URLs. Here’s what came back, counting each original once.

| Route to readable text | Original URLs | Decision |
|---|---:|---|
| Original page | 21 | Queue for content review |
| Archive only, target consistent with the citation | 3 | Queue for content review |
| Archive only, target differed | 3 | Hold until the match can be checked |
| Neither route returned readable text | 17 | Record the gap and retain the citation |

**Two of the six test packets yielded no readable text.** I kept them in the sample. Substituting more accessible sources could make the task look easier than it is. A blocked page tells me what I could access that day. It says nothing about whether a movement occurred.

The 24 URLs ready for initial review still need to be checked against the cited versions and the claims they support. The pilot also excludes locations with ten or more citations, so its results won’t generalize to the full report.

## How I would decide whether to expand

Two independent readers fluent in the source language would label the evidence, with a third resolving disagreements. Separate reviewers would work from the same redacted material, one unaided and one checking AI extractions against the full text. Neither would see the published totals. Each proposed movement would need a matching origin, destination, arrival window, exact count and supporting passage.

I would consider a larger study only if all six test packets can be evaluated, median active review time falls by at least 20%, and the F1 score for exact matches stays within 0.02 of the unaided score or improves. F1 accounts for both missed events and incorrect inclusions. Any unsupported inclusion in the assisted review or any privacy incident would stop expansion.

For now, expansion is on hold. The next step is to pursue permitted access to the missing material and verify the archive matches. Until the evidence and privacy checks are complete, software development uses fictional examples.

[Source report and methods, Appendix A](https://ysph.yale.edu/download-file/dbbd8c9e-0615-435a-896c-e361311211c8/) · [Publication and Appendix III](https://ysph.yale.edu/hrl/news-article/counting-the-taken-38601-of-ukraines-children-moved-to-russia-and-occupied-crimea/) · [Back to the portfolio](../README.md)
