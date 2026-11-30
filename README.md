# NYC Flight Delay Analysis and Prediction

**Found what drives flight delays out of New York City airports and predicted departure delays with machine learning.**

Team project for STAT 232 (team "Red Squadron"). Built in R. My role: coder and model builder.

---

## Questions

1. How does departure time affect delays?
2. Which New York airports have the longest delays?
3. Do airlines differ in delay performance?
4. How does weather affect delays?
5. Can machine learning predict delays accurately?

## Data

`nycflights13`: every flight that left a New York City airport (JFK, LaGuardia and Newark) in 2013, with airline, airport, schedule and weather data.

## Approach

- **Exploration:** delays by hour, day, month, airport and airline.
- **Statistical models:** quadratic regression on departure time and airport.
- **Machine learning:** random forest, gradient boosting (GBM) and neural networks.
- **Evaluation:** MAE, RMSE and R², plus feature importance.

## Results

- **Departure time and airport have statistically significant effects on delays**, but on their own explain only a small share of the variation (low R²).
- **Random forest regression** was the final model: mean absolute error **20.98 minutes**, root mean squared error **38.23 minutes**. The gap between the two shows a small number of very long delays.
- **Next step:** add more predictors, such as weather, to improve accuracy.

## Files

| File | What it is |
|---|---|
| `Group7FinalProjectRedSquadron.Rmd` | Full analysis and models in R Markdown |
| `232 final report.pdf` | Final report |
| `ProjectProposal_RedSquadron_R.Rmd` | Project proposal |

## Skills

R · Regression · Random forest · Gradient boosting · Neural networks · Model evaluation (MAE, RMSE, R²)
