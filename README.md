# Digital Health & Fitness Intelligence Platform
An interactive Power BI dashboard containing insights on sample users' wellness, movement, performance, and overall health.

## Dashboard Preview
<img width="1920" height="1080" alt="Digital_Health_Executive_Overview" src="https://github.com/user-attachments/assets/5e86549e-454b-49f9-8e20-a5e9430b762a" />

## Report Pages
<img width="1920" height="2160" alt="Digital_Health_Fitness_Report_Previews" src="https://github.com/user-attachments/assets/9a82fc83-6a5f-4cf6-9e42-f4ec80b1fbcd" />

- 01 | Executive Health & Wellness Overview | Executive KPIs, monthly trends, activity goals and performance scorecards
- 02 | Physical Activity & Movement Intelligence | Calendar heatmap, rolling 7-day and 30-day averages, weekday versus weekend analysis
- 03 | Sleep Duration & Recovery Analytics | Sleep consistency, duration distributions and lagged activity associations
- 04 | Cardiovascular Metrics & Activity Analysis | Recorded heart rate trends, distributions and activity correlations
- 05 | Energy Expenditure & Activity Analysis | Recorded calories, activity relationships and user-level comparisons
- 06 | User Performance & Behavioral Segmentation | Dynamic rankings, activity segments and user performance leaderboards
- 07 | Activity Goal Attainment & Consistency | Configurable step targets, achievement percentages and consecutive-day streaks
- 08 | Advanced Wellness Analytics & Statistical Intelligence | Pearson correlation matrix, Z-score anomaly detection and walk-forward baseline evaluation

## Key Analytical Insights
<img width="797" height="747" alt="key-analytical-insights" src="https://github.com/user-attachments/assets/944193cc-fbb8-41b4-8a4c-dbbd111e2a51" />

### Additional analytical findings
- Weekend activity averaged 21.4% higher than weekday activity.
- Steps and recorded calories had a Pearson correlation coefficient of 0.955.
- 1,822 user-days met the illustrative 10,000-step reporting target.
- The longest consecutive target-achievement streak was 17 days.
- Statistical analysis identified 245 descriptive activity outliers using individual user Z-scores.

## Semantic Model
<img width="1847" height="970" alt="smantic-model" src="https://github.com/user-attachments/assets/3ce1c8b7-70b1-4cec-a50c-f41deb2b8374" />

## Power Query
<img width="1902" height="1025" alt="power-query" src="https://github.com/user-attachments/assets/d92ef8d8-a02a-49be-b753-b7d8b81524ec" />

## DAX Calculations
### Average Daily Calories
DEFINE
    MEASURE 'FactFitnessActivity'[Avg Daily Calories] = DIVIDE([Total Calories], [User Days])

EVALUATE
    SUMMARIZECOLUMNS(
        "Avg Daily Calories", [Avg Daily Calories]
    )

### Average Daily Steps
DEFINE
    /// Mean per user-day, not total cohort steps per calendar day.
    MEASURE 'FactFitnessActivity'[Avg Daily Steps] = DIVIDE([Total Steps], [User Days])

EVALUATE
    SUMMARIZECOLUMNS(
        "Avg Daily Steps", [Avg Daily Steps]
    )

### Calories Per 1000 Steps
DEFINE
    /// Descriptive ratio of aggregate recorded calories to aggregate steps.
    MEASURE 'FactFitnessActivity'[Calories per 1000 Steps] = DIVIDE([Total Calories]*1000, [Total Steps])

EVALUATE
    SUMMARIZECOLUMNS(
        "Calories per 1000 Steps", [Calories per 1000 Steps]
    )

## Advanced DAX Calculations
### Sleep Standard Deviation
DEFINE
    /// Population standard deviation of observed sleep durations.
    MEASURE 'FactFitnessActivity'[Sleep SD] = IF([User Days]>1,STDEV.P(FactFitnessActivity[Sleep Hours]),IF([User Days]=1,0))

EVALUATE
    SUMMARIZECOLUMNS(
        "Sleep SD", [Sleep SD]
    )

### Steps Standard Deviation
DEFINE
    /// Population SD of daily step observations; not a daily cohort SD.
    MEASURE 'FactFitnessActivity'[Step SD] = IF([User Days]>1,STDEV.P(FactFitnessActivity[Steps]),IF([User Days]=1,0))

EVALUATE
    SUMMARIZECOLUMNS(
        "Step SD", [Step SD]
    )

### Correlation Coefficient
DEFINE
    /// Pearson correlation; returns blank on zero variance or no single row/column metric.
    MEASURE 'FactFitnessActivity'[Correlation Coefficient] = VAR a=SELECTEDVALUE(CorrelationRow[Metric])
VAR b=SELECTEDVALUE(CorrelationColumn[Metric])
VAR t=SELECTCOLUMNS(FactFitnessActivity,"X",SWITCH(a,"Steps",FactFitnessActivity[Steps],"Calories",FactFitnessActivity[Calories Burned],"Heart rate",FactFitnessActivity[Avg Heart Rate],"Sleep",FactFitnessActivity[Sleep Hours]),"Y",SWITCH(b,"Steps",FactFitnessActivity[Steps],"Calories",FactFitnessActivity[Calories Burned],"Heart rate",FactFitnessActivity[Avg Heart Rate],"Sleep",FactFitnessActivity[Sleep Hours]))
VAR mx=AVERAGEX(t,[X])
VAR my=AVERAGEX(t,[Y])
RETURN IF(NOT ISBLANK(a)&&NOT ISBLANK(b),DIVIDE(SUMX(t,([X]-mx)*([Y]-my)),SQRT(SUMX(t,([X]-mx)^2)*SUMX(t,([Y]-my)^2))))

EVALUATE
    SUMMARIZECOLUMNS(
        "Correlation Coefficient", [Correlation Coefficient]
    )


### Connect with me!!

[LinkedIn](https://www.linkedin.com/in/andre-king-mfa-19b397104)

[GitHub](https://github.com/AKPPD2783)

[Email](mailto:dwayne10000@gmail.com)

---

If you found this project interesting, feel free to explore my other data analytics projects!
