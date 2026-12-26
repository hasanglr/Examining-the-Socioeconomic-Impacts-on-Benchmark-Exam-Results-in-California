# What gets lost when you map Chicago’s SAT results?

In 2020–21, 21 Chicago schools reported that **0% of pupils met the SAT college readiness benchmark**. Matching the results to the school admissions file by ID would leave **13 of those 21 schools** off the map.

![Of 144 reporting schools, 110 matched the admissions file and 34 did not. Eight matched schools and 13 unmatched schools reported 0%.](docs/figure.png)

[Match counts (CSV)](docs/figure.csv) · [SAT results](data/assessment_psatsat_schoollevel_2022.xlsx) · [School locations](data/Chicago%20Public%20Schools%20-%20School%20Admissions%20Information%20SY2021) · [Original analysis in R](project_code.Rmd)

## Following a school through the files

The assessment workbook lists 166 schools for that year. In the *Adjusted Data* sheet, 22 had a blank percentage. I kept every numeric result, including zero, and counted each school ID once because a school can list several programmes.

Among schools that matched, **7%** reported a zero. Among those that didn’t, the figure was **38%**. Restricting the analysis to schools with a location would disproportionately exclude schools at the bottom of the distribution.

The original coursework explores neighbourhood characteristics and college readiness. It also filters out census tracts with a mean of zero. The counts above check coverage at school level, before that step.

The repository address retains its original California label. The school records and analysis cover Chicago, Illinois.
