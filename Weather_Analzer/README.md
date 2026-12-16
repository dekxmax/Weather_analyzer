# Weather Analyzer

A Streamlit dashboard for historical weather, forecasts, comparisons, and extreme weather summaries using Open-Meteo.

## Run locally

1. Install Python 3.9 or newer.
2. Open a terminal in this folder (`Weather_Analzer`).
3. Install dependencies: `python -m pip install -r requirements.txt`.
4. Start the dashboard: `python -m streamlit run App.py`.

No API key or account is needed for personal, non-commercial use. Historical weather comes from Open-Meteo's archive and forecasts support up to 16 days. See [Open-Meteo's terms](https://open-meteo.com/en/terms) for usage and attribution requirements.

Enter multiple locations separated by semicolons. To disambiguate a city, include its country, for example `Paris, France; London, UK`.
