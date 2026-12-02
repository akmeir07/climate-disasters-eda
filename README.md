# What drives the economic cost of climate disasters?

Exploratory data analysis of climate events around the world in 2020 to 2025.
Author: Akmeiir Amirseit.

**Repository:** [github.com/akmeir07/climate-disasters-eda](https://github.com/akmeir07/climate-disasters-eda) · **Portfolio:** [akmeir07.github.io](https://akmeir07.github.io) · **All my projects:** [github.com/akmeir07](https://github.com/akmeir07)

| File | What it is |
|---|---|
| [`climate_disasters_eda.ipynb`](climate_disasters_eda.ipynb) | The full analysis, runs from top to bottom |
| `global_climate_events_economic_impact_2020_2025.csv` | The data (one climate event per row) |
| [`key_chart.png`](key_chart.png) | The key chart shown below |

## 1. Question

What drives the economic cost of a climate disaster: how severe it is, how long it lasts, or where it happens? And do money losses and human losses follow the same pattern?

## 2. Data

- **Source:** the Global Climate Events and Economic Impact 2020–2025 dataset; the CSV file is in this folder.
- **One row:** one climate event, such as a flood, a heatwave or an earthquake.
- **Size:** 3,000 rows and 20 columns: event identifier, date, country, event type, severity, duration in days, affected population, deaths, injuries, economic impact in million US dollars, infrastructure damage score, response time in hours, international aid in million US dollars, and a few calculated columns. There are no missing values and no duplicate rows.

## 3. Method

- **Data quality check:** I plotted the events recorded in Qatar on a world map. They were scattered across the whole planet instead of one small area, which showed that the latitude and longitude columns are random, so I removed them.
- **Summary indicators by event type and country:** number of events, total economic impact, deaths per event and the share of the cost covered by international aid, because they answer the question directly.
- **Relationships:** a correlation heatmap and scatter plots to compare how severity and duration relate to cost and to infrastructure damage.
- **Comparisons between countries:** interactive Plotly charts of cost, infrastructure damage and deaths by country and event type.

## 4. Main result

How long an event lasts matters more for cost than how severe it is: the correlation with cost per person is 0.52 for duration and only 0.21 for severity, while severity is linked more to injuries, deaths and infrastructure damage. The three longest event types (heatwaves, droughts and cold waves, 26 to 28 days on average) caused 81% of all economic damage. Money loss and human loss do not follow the same pattern, and only 2 of 3,000 events received any international aid.

![Three long-lasting event types caused 81% of all damage](key_chart.png)

## 5. What I learned

I learned to question a dataset before trusting it: one map was enough to show that a column was not real. I also learned that "worse" can mean different things, so I report money losses and human losses separately.

## How to run

1. Keep `global_climate_events_economic_impact_2020_2025.csv` in the same folder as the notebook.
2. Open the notebook in Jupyter or Google Colab and choose **Run all**.

Python libraries: pandas, NumPy, Matplotlib, Seaborn, Plotly.
