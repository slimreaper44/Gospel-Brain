# Gospel Brain — Ben Clark

A static, interactive personal scripture-study archive generated from the December 8, 2026 Gospel Library export. The website uses local HTML, CSS, JavaScript, and a generated data file; no libraries, accounts, or external scripts are required for the core website.

## Preview on Windows

1. Extract the ZIP to a folder.
2. Open `index.html` in your browser. If your browser restricts local files, open a terminal in that folder and run `python -m http.server 8000`, then visit `http://localhost:8000`.
3. Select a scripture or tag, rotate the 3D graph, or use the 2D button. Drag to rotate (3D) or pan (2D); Shift+drag pans in 3D. Scroll or use +/− to zoom; fit resets the zoom and pan. Use the search results for precise node selection. On a small screen, scroll below the graph for details.

## Before publishing: privacy review

The generated `data.js` includes 3,321 non-journal entries, including 307 written annotations, all original tags from the non-journal entries, source links, titles, language codes, and creation years. The 18 journal entries, notebooks, study-set fields and full timestamps are not included. The source CSV is not included. Some non-journal annotations and tags may still be personal. **Review them before committing anything to a public repository.** The separately supplied private review text is not intended for GitHub.

To exclude individual records, put their entry IDs (one per line, as listed in the private review text) in a private file such as `exclude.txt`. From this folder, run:

```powershell
python tools/build_data.py "C:\path\to\NotesDownload.csv" data.js "C:\path\to\exclude.txt"
```

Keep the original CSV, review text, and exclusion list outside the public repository. Public GitHub commit history can retain earlier copies even after deletion. If a privacy-sensitive record is published, deleting it from the latest version is not enough.

## Publish free with GitHub Pages

1. Create a repository named `gospel-brain` in your GitHub account. Review the privacy note above before making it public.
2. Upload the extracted files so `index.html`, `styles.css`, `app.js`, `data.js`, `config.js` and `.nojekyll` are at the repository root. You may also upload the README and conversion script. Do not upload your original CSV or private review file. Commit to `main`.
3. Go to **Settings → Pages → Build and deployment → Deploy from a branch**. Select `main` and `/ (root)` and save.
4. Once GitHub Pages has deployed, the expected address is `https://YOUR-USERNAME.github.io/gospel-brain/`. The actual address is shown in Settings → Pages.
5. Share that link. To share a specific passage, select it and copy the address bar; the URL fragment identifies the selected node.

## Updating the archive

Export a fresh Gospel Library CSV and keep it outside the repository. From the extracted website folder run:

```powershell
python tools/build_data.py "C:\path\to\new-export.csv" data.js
```

If using a privacy exclusion list, pass it as the third argument after `data.js` each time. Review new notes, preview, and commit the regenerated `data.js`. The graph, counts, search, study charts and suggested passage-coverage status update automatically. The eight editorial frameworks are curated in `tools/build_data.py`; edit that list to add your own frameworks. The converter requires Python 3 and its standard library only.

## How the graph is constructed

- **Passages:** grouped by source path and paragraph/verse identifier. Distinct verse ranges remain distinct nodes; overlapping ranges are not treated as identical. Records in different languages can appear under one source node. Source labels for non-scripture documents are derived from their URL slugs, not fetched article titles.
- **Original tags:** edges are generated from tags explicitly attached to export records. Source-to-source related passages use shared tags.
- **Detected cross-references:** recognized explicit scripture references in written notes link to overlapping source records. The detection is heuristic and misses shorthand and implicit references.
- **Collection links:** optional category edges to standard works and other source collections. Toggle them on to see all stored connections.
- **Editorial frameworks:** eight suggested thematic study paths, with supporting passages, counterarguments and coverage gaps. Dashed links identify these suggestions; they are not automatically attributed to Ben. Gap status means no direct overlapping verse record was detected in the published dataset, not that a verse has never been studied. No generative AI was used to invent original notes.
- **Highlights:** the CSV does not contain the full selected text of most highlights; the website displays the source reference and any written annotation, then links to Gospel Library. Some records have no valid source URL.
- **3D:** deterministic three-dimensional coordinates, collection clusters, perspective projection, rotation, zoom and local radial layouts, rendered in a browser canvas. This is a knowledge graph, not a simulation of an anatomical brain. The global view is deliberately dense; search and local views make it navigable.
- **Ask the archive:** local keyword retrieval, not a generated answer; no API or network use for this mode. The study timeline aggregates entry creation years rather than time spent reading.

## Optional generative AI assistant

An optional server prototype is in `optional-ai/server.mjs`. GitHub Pages cannot host a backend; deploy the server separately (Node.js 20+, HTTPS through your host), with the same public `data.js` in its parent folder. Set server-side environment variables `OPENAI_API_KEY`, `OPENAI_MODEL` (a model accessible to your account), `ALLOWED_ORIGINS` (your Pages origin, e.g. `https://YOUR-USERNAME.github.io`), `HOST` and `PORT` as required by your host. For local testing, `node optional-ai/server.mjs` listens on `127.0.0.1:8787` by default. Set `window.GOSPEL_AI_ENDPOINT` in `config.js` to your endpoint URL ending in `/ask`. Never put keys in that file. Rebuild/update the server's data alongside the static site.

The prototype retrieves relevant public records server-side and submits them to the OpenAI Responses API. It includes simple per-IP and global rate limits and an origin allowlist, but these are not sufficient to secure a public paid API. Before public activation, implement hosting-level authentication or bot protection, persistent rate limits, HTTPS, logging policy, and spending controls. Model usage and server hosting can cost money. No API key was supplied; live AI generation has not been tested or activated. Local keyword retrieval is already enabled and free.

## Verification

The core UI was tested in Chromium by embedding the exact local assets in a test page because direct localhost/file navigation was restricted in the test environment. Checks passed for initial data counts, search for Genesis 2:23, opening its annotation, 2D/3D switching, drag rotation, eight frameworks, analytics, archive retrieval, book/chapter filtering, and absence of JavaScript exceptions. The files have not yet been deployed to GitHub Pages or tested against a live OpenAI API. No original CSV is needed at runtime.
