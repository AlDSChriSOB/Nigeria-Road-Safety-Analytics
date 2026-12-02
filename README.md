# Nigeria Road Crash Burden and Vehicle Involvement

Which states report rising crash counts, and how does national vehicle involvement change?

Open `index.html` to review results and download the CSV tables. Run `python run.py --test` with Python 3.10+ for the included offline snapshot. To regenerate from official release files, install openpyxl and use `python run.py --refresh --test`. The snapshot holds derived aggregate fields only; raw provider workbooks are not distributed.

## Scope
State-quarter aggregates from the NBS Q1 2026 workbook using FRSC records. No road segment, time of day, enforcement history, or multivariate linked incident rows. Counts depend on reporting and exposure. Deaths per 100 reported crashes are not a fatal-crash probability. Vehicle shares cannot be interpreted as risk without vehicle-distance denominators.

## Sources
- [Official publication](https://microdata.nigerianstat.gov.ng/index.php/catalog/164/downloads)
