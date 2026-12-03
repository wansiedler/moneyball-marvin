# moneyball-marvin

Scripts that pull MLB stats through the public `statsapi` and load them into Snowflake.

- `historical_data_grab.py` fetches historical batting and pitching data and writes it with `write_pandas`.
- `new_game_dbt_sync.py` syncs new games and triggers the dbt models.
- `data/` holds sample CSV exports (Nationals roster, schedule, season batting and pitching).

## Setup

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

Snowflake credentials are read from the environment, nothing is stored in the repo.

## Origin

Re-hosted from [StevenPrefect/moneyball_marvin](https://github.com/StevenPrefect/moneyball_marvin) (Steven, Prefect, December 2024). The upstream carries no open-source license, so no license is granted by this repository; all rights remain with the original author.
