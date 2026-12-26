# What gets lost when you map Chicago’s SAT results?

In 2020–21, 21 Chicago schools reported that **0% of pupils met the SAT college readiness benchmark**. Matching the results to the school admissions file by ID would leave **13 of those 21 schools** off the map.

![Of 144 reporting schools, 110 matched the admissions file and 34 did not. Eight matched schools and 13 unmatched schools reported 0%.](docs/figure.png)

[Match counts (CSV)](docs/figure.csv) · [SAT results](data/assessment_psatsat_schoollevel_2022.xlsx) · [School locations](data/Chicago%20Public%20Schools%20-%20School%20Admissions%20Information%20SY2021) · [Original analysis in R](project_code.Rmd)

## Following a school through the files

The assessment workbook lists 166 schools. In the *Adjusted Data* sheet, 22 had a blank percentage. I kept every numeric result, including zero, and counted each school ID once because a school can list several programmes.

Among schools that matched, **7%** reported a zero. Among those that didn’t, the figure was **38%**. A reader looking only at the mapped schools would miss a disproportionate share of the lowest results.

## Why location mattered

I originally wanted to know how college readiness varied with the social and economic conditions around a school. I used **sf** in R to place schools in census tracts and joined their average results to American Community Survey data.

I fitted a linear regression, checked whether the errors clustered using **Moran’s I**, and explored two alternatives. A spatial error model accounts for similarities between nearby areas. **Geographically weighted regression** lets the estimated relationships vary across Chicago.

The original regression also excluded tracts with an average of zero. The count above checks which schools we lost before that step. A school’s location also tells us little about where its pupils live.

The repository address retains its original California label. The school records and analysis cover Chicago, Illinois.
