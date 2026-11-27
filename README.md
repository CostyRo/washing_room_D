# Grozavesti D WasherRoom App

Real-time dorm laundry status tracker built with **FastAPI**, **aiohttp**, and the **Samsung SmartThings API**, monitoring four washing machines (`M1`–`M4`) and tracking active cycle followers.

## Features

- **Live Machine Status:** Queries the Samsung SmartThings `samsungce.washerOperatingState` endpoint for remaining cycle time (`M1`–`M4`).
- **Cycle Follower Tracking:** Tracks how many clients are following each running machine via `/followers/{id}/{close}` and resets followers automatically when a new cycle starts.
- **Async FastAPI Backend:** Non-blocking SmartThings API requests via `aiohttp` paired with a lightweight vanilla HTML/CSS/JS frontend (`static/`).

## API Endpoints

- `GET /` — Serves the static frontend (`static/index.html`).
- `GET /washer-info/{id}` — Returns `remaining_time`, follower count (`no IPs`), and whether the caller IP is following machine `id` (`1`–`4`).
- `GET /followers/{id}/{close}` — Subscribes (`close=0`) or unsubscribes (`close=1`) the caller IP to machine `id`.

## Setup

1. Clone the repository and install dependencies:

   ```bash
   git clone https://github.com/CostyRo/washing_room_D.git
   cd washing_room_D
   pip install -r requirements.txt
   ```

2. Create a `.env` file with your SmartThings Personal Access Token and device IDs:

   ```env
   TOKEN=your_smartthings_bearer_token
   M1=device_id_1
   M2=device_id_2
   M3=device_id_3
   M4=device_id_4
   ```

3. Start the server:

   ```bash
   uvicorn server:app --reload
   ```

## License

MIT — see [LICENSE](LICENSE).
