# Gospel Brain — Ben Clark

A static, interactive personal scripture-study archive generated from the December 8, 2026 Gospel Library export. The website uses local HTML, CSS, JavaScript, and a generated data file; no libraries, accounts, or external scripts are required for the core website.


## How the graph is constructed

- **Passages:** grouped by source path and paragraph/verse identifier. Distinct verse ranges remain distinct nodes; overlapping ranges are not treated as identical. Records in different languages can appear under one source node. Source labels for non-scripture documents are derived from their URL slugs, not fetched article titles.
- **Original tags:** edges are generated from tags explicitly attached to export records. Source-to-source related passages use shared tags.
- **Detected cross-references:** recognized explicit scripture references in written notes link to overlapping source records. The detection is heuristic and misses shorthand and implicit references.
- **Collection links:** optional category edges to standard works and other source collections. Toggle them on to see all stored connections.
- **Editorial frameworks:** eight suggested thematic study paths, with supporting passages, counterarguments and coverage gaps. Dashed links identify these suggestions; they are not automatically attributed to Ben. Gap status means no direct overlapping verse record was detected in the published dataset, not that a verse has never been studied. No generative AI was used to invent original notes.
- **Highlights:** the CSV does not contain the full selected text of most highlights; the website displays the source reference and any written annotation, then links to Gospel Library. Some records have no valid source URL.
- **3D:** deterministic three-dimensional coordinates, collection clusters, perspective projection, rotation, zoom and local radial layouts, rendered in a browser canvas. This is a knowledge graph, not a simulation of an anatomical brain. The global view is deliberately dense; search and local views make it navigable.
- **Ask the archive:** local keyword retrieval, not a generated answer; no API or network use for this mode. The study timeline aggregates entry creation years rather than time spent reading.
