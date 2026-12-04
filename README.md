# Gotland blackout planner – data file

`gotland_planner.json` is the output of the Fixathon *Blackout Resilience Planner* model (code in the private repo chiharum38/fixathon-blackout-planner, `export_lovable.py`), read by the team's Lovable frontend.

- Real data: Region Gotland population (SCB), grid connection (Svenska kraftnät), SE3 demand and prices (ENTSO-E via Rebase), Visby temperature and irradiance (SMHI), heating intensity (Energimyndigheten EN0103_9, Boverket).
- **The six sites are illustrative typical sites, not Region Gotland's real facilities**, and their map positions are approximate town centres. Many prices are placeholders. Treat results as early estimates.

Raw link: https://raw.githubusercontent.com/chiharum38/gotland-blackout-data/main/gotland_planner.json
