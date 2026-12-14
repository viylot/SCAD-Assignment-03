# SCD Assignment 3: LibSeat and CampusEats load-test spikes

AI tool: Claude Sonnet 5.5 (Anthropic). Tested with Python 3.12, FastAPI 0.168, Uvicorn 0.56, Locust 2.48.

## Setup
```bash
pip install -r requirements.txt
```

## Q3: LibSeat booking endpoints (`q3/`)
- `app.py`: `/v1/bookings` (300 ms confirmation inside the request) and `/v2/bookings` (queue + worker thread, returns `{"status": "received"}`), plus `/v2/stats` (queue depth, confirmed count, longest wait). `WORKERS` env var sets the number of worker threads (default 1).
- `locustfile.py`: classes `V1Student` and `V2Student`, `wait_time = between(0.5, 1.5)`.
- Run one test (starts the server, runs Locust headless for 40 s, spawn rate 50/s, stops the server):
```bash
cd q3 && mkdir -p results
./run_test.sh V1Student 100     # also: V1Student 200, V2Student 100, V2Student 200
```
- Interactive UI instead: `uvicorn app:app --port 8000` then `locust -f locustfile.py V1Student --host http://127.0.0.1:8000` and open http://localhost:8089.

## Q4: CampusEats polling vs SSE (`q4/`)
- `app.py` (54 lines): `/status/{id}` for polling, `/stream/{id}` for server-sent events, simulator that changes one of 50 orders every 0.2 s.
- `locustfile.py`: `PollUser` (every 2 s) and `SSEUser` (stream held 20 s); both report a custom `STALENESS` metric (time from status change to client seeing it).
- Run: `cd q4 && mkdir -p results && ./run_test.sh PollUser 50` (also `PollUser 100/200`, `SSEUser 50/100/200`).

## Results
CSV output of the runs used in the report is in `q3/results/` and `q4/results/`.
Note: server and Locust ran on the same single-CPU machine, so absolute numbers will differ on yours.
