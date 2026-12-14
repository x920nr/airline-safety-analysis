# Airline Safety Analysis

By **Hassan Abdi**, Moringa School Data Science (Summative Lab: Jet Airline Safety)

## Business problem

An airline insurance company wants to know **which airplane makes and models are the safest** when an
accident happens. "Safe" means two things:

- people on board are rarely **killed or seriously injured**
- the airplane is rarely **destroyed**

The client only wants **professional builds** that could still be flying (**1983 onwards**), and wants
**separate advice for small and large airplanes**. It also wants to know which **conditions** affect safety.

## Data

NTSB aviation accident data, 1948–2023 (`data/AviationData.csv`): **88,889 accidents, 31 columns**.

## Data cleaning

Notebook: [`Aviation_Accidents_Cleaning.ipynb`](Aviation_Accidents_Cleaning.ipynb)

| Step | What I did | Rows left |
|---|---|---|
| Load | read the CSV with `encoding="latin-1"` | 88,889 |
| Filter | accidents from 1983 onwards | 85,289 |
| Filter | only confirmed airplanes (`Aircraft.Category`) | 24,441 |
| Filter | only professional builds (not amateur-built) | 21,447 |
| Make | upper case + removed spaces ("Cessna" = "CESSNA"), kept makes with 50+ accidents | 17,892 |
| Model | removed missing models, created `Make.Model` (118 model names were shared by 2 makes) | 17,879 |

New columns I created:

- `Total.People` = fatal + serious + minor + uninjured (only when all 4 are known)
- `Fatal.Serious.Proportion` = (fatal + serious) ÷ total people
- `Destroyed` = 1 if the airplane was destroyed, 0 if not
- Cleaned `Engine.Type`, `Weather.Condition`, `Purpose.of.flight`, `Broad.phase.of.flight` and
  `Number.of.Engines` ("Unknown"/"UNK" → missing, 0 engines → missing)
- Dropped `Schedule` (88% missing)

The clean data is saved in `data/aviation_cleaned.csv` (17,879 rows, 35 columns).

## Analysis

Notebook: [`Aviation_Accidents_Data_Analysis.ipynb`](Aviation_Accidents_Data_Analysis.ipynb)

- **Small vs large:** for each plane type I took the largest number of people ever recorded on board.
  20 or more = **large**, 1–19 = **small**.
- Used `groupby` to get the **mean injury proportion** and the **destruction rate** for each make and model.
- Only compared groups with **at least 10 accidents**, so results are not just luck.

### Large airplane models

![Large models](images/large_models.png)

| Model | Mean injury | Destroyed | Accidents (injury data) |
|---|---|---|---|
| **Boeing 777** | 0.0% | 2.8% | 38 |
| Boeing 787 | 0.3% | 0.0% | 12 |
| Boeing 737 | 8.2% | 7.4% | 197 |

### Small airplane models

![Small models](images/small_models.png)

| Model | Mean injury | Destroyed | Accidents (injury data) |
|---|---|---|---|
| **Cessna 180J** | 4.5% | 0.0% | 22 |
| **Piper PA-20** | 5.0% | 0.0% | 20 |
| Cessna 195 | 6.3% | 0.0% | 29 |

### Destruction rate by make

![Destruction by make](images/destroyed_by_make.png)

### Factor 1: Weather

![Weather](images/weather.png)

In bad weather (**IMC**, flying by instruments) the mean injury proportion was **64.8%**, compared with
**26.3%** in good weather (**VMC**). Airplanes were destroyed in **36.8%** of IMC accidents versus **7.2%**
in VMC, about **5 times more often**.

### Factor 2: Engine type

![Engine type](images/engine_type.png)

**Turbo fan** engines had the lowest mean injury proportion (**8.9%**), compared with **29.2%** for
reciprocating (piston) engines. Their destruction rates were close (8.8% vs 7.9%).

## Recommendations

1. **Large airplanes:** the **Boeing 777** had the best results. The **Boeing 737** has far more data
   (197 accidents) with a low injury rate (8.2%), so it is the most reliable choice.
2. **Small airplanes:** the **Cessna 180J** and **Piper PA-20** had low injury rates and were never destroyed
   in the accidents recorded.
3. **Weather:** charge more, or require instrument training, for operators that often fly in **IMC** conditions.
4. **Engine type:** turbo fan aircraft are a lower injury risk than piston aircraft.

## Limitations

- The data only has **accidents**, not the total number of flights, so these are not "risk per flight".
- Some models have only 10–20 accidents, so their results could be due to luck.
- Small/large is an **estimate** from the most people recorded on board, not real seat counts. For example,
  a few Cessna 172 variants were labelled "large", which is probably a data error.
- Weather and engine type show **associations**, not proof of cause.
- Some manufacturers still appear under two names (e.g. "AIR TRACTOR" and "AIR TRACTOR INC").

## Repository structure

```
├── Aviation_Accidents_Cleaning.ipynb       # loading, inspection and cleaning
├── Aviation_Accidents_Data_Analysis.ipynb  # analysis, charts and recommendations
├── data/
│   ├── AviationData.csv                    # original data
│   ├── USState_Codes.csv
│   └── aviation_cleaned.csv                # cleaned data
├── images/                                 # charts used in this README
└── README.md
```
