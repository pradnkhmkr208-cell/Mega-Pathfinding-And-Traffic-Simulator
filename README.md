# Mega Pathfinding & Traffic Simulator

Interactive pathfinding and multi-stop delivery route simulator built as a 2-member team project.

## Live Demo
- Frontend (GitHub Pages): https://github.io
- Repository: https://github.com
- Note: GitHub Pages serves `index.html` in offline fallback mode. Run `backend_logic.py` locally for live FastAPI responses.


## Key Features
- Pathfinding comparison between **Dijkstra** and **A\*** on a weighted city graph.
- Multi-stop delivery route ordering using a **greedy** flow.
- Interactive multi-stop selection and relative timing (`performance.now()`) in the browser.
- Automatic client-side fallback when the local API is unreachable.

## Project Structure
- `index.html` — UI, visualization, `fetch()` integration, and offline fallback.
- `backend_logic.py` — FastAPI service (`GET /api/navigate`) with graph data, heuristics, Dijkstra, A\*, and greedy delivery routing.

## Simulated Data & Timing Note
- Traffic delays, heuristic estimates, and offline fallback timings are simulated rather than live map feeds.
- Browser `performance.now()` reflects relative end-to-end timing (API round-trip locally, or fallback execution on GitHub Pages), not an isolated algorithm benchmark.

## Run Locally
```bash
pip install fastapi uvicorn
uvicorn backend_logic:app --reload
```

Then open `index.html` in a browser (default local API: `http://127.0.0.1:8000`).

## Limitations
- Greedy multi-stop ordering is fast, not guaranteed globally optimal.
- Graph structure and edge weights are fixed in code rather than loaded from an external dataset.

## Contributors
- Pradnya Suhas khamkar (`@pradnkhmkr208-cell`)
- Sairaj Ajit Tivale 
