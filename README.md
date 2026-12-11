# Power Rangers: U.S. Power Generation Dashboard

An interactive Streamlit dashboard for exploring monthly U.S. electricity generation by state, energy source, and producer type. 

## Run the Dashboard Locally

Need Docker and Git before you can run. 

```bash
git clone https://github.com/mkuhn23/Power-Rangers_4723Project.git
cd Power-Rangers_4723Project
docker compose up -d
```

Open http://localhost:8501/ in your browser.

### Data and Database Setup

The repository includes `my_database.db`, a populated SQLite database containing monthly electricity generation data from U.S. Energy Information Administration (https://www.eia.gov/electricity/data/state/), so no separate download or seed step required. Docker Compose mounts the database into the Streamlit container at start. No credentials needed. 

### Stop the Dashboard

In repository folder, run:

```bash
docker compose down
```
