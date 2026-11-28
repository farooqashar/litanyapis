Litany-APIs

https://litany-of-apis.herokuapp.com/


## Setup

The app reads two API keys from the environment (see `.env.example`). On Heroku, set them as config vars:

- `NASA_API_KEY`: optional. Without it, the `/nasa` page uses NASA's public `DEMO_KEY`, which has a low hourly limit.
- `URLSCAN_API_KEY`: needed for the `/urlscan` page, which shows a short message when it isn't set.
